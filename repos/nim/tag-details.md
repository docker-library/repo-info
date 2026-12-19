<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `nim`

-	[`nim:2`](#nim2)
-	[`nim:2.2`](#nim22)
-	[`nim:2.2.14`](#nim2214)
-	[`nim:2.4`](#nim24)
-	[`nim:2.4.2`](#nim242)
-	[`nim:2.4.4`](#nim244)
-	[`nim:latest`](#nimlatest)

## `nim:2`

```console
$ docker pull nim@sha256:0d8b72290e0dc92798e74cd61b3b0a305a56f87374ce09880c7da503cabad733
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `nim:2` - linux; amd64

```console
$ docker pull nim@sha256:e042a0311748919e15a88331bf74b90c05a2ba34b94c19794e3345f82d2c7d29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.6 MB (200554650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d6c12a571fb7ac05489d74ac6221704830eadc6c7510fb24f4d1d0a9241106`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:55 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:55 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:55 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbf9b0044e392f203bc61e262f42e7f22018824157a0ea188f59d8b36e8e0ee`  
		Last Modified: Tue, 15 Dec 2026 19:35:15 GMT  
		Size: 125.6 MB (125550745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c57d438f778e0c03b909246ba137e345f14368d821bb6b93c143e9061853cb`  
		Last Modified: Tue, 15 Dec 2026 19:35:13 GMT  
		Size: 46.8 MB (46755781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd114fd24c540fc09c291ea18c5ff52fd410da09ddc1896d5b3039bd2e1c8c12`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:be5562205f54c0ad49d239e6390d93fc8fb8ad32ed1cd32ce2038b7cfc3598da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5631d1a87fa61840986f8798afb07bfcf820e32e2a01be8eea715620ec8d0467`

```dockerfile
```

-	Layers:
	-	`sha256:a3707d7982f1874e69505b8fbf9d4100508a6dd3045babde6aff68d4589b6dc5`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2` - linux; arm variant v7

```console
$ docker pull nim@sha256:292038ff705dd0931f6d97dcef7ec06854b85d42f75cd6173b93d25ed0476965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.4 MB (172371458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8faf7b8bf07d464609f67eff5a4c401cf83c6490b095548a1c32e182f5de0bad`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:36:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:36:13 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:36:17 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:36:18 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:36:18 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce1e1380619f2fca23e0e2efc576fe084c4874111ecd180dd4ac87e0c1b1bec4`  
		Last Modified: Tue, 15 Dec 2026 19:36:32 GMT  
		Size: 93.6 MB (93587284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c350a22bc1056de9fb3c6b70e8154ff846145bd48c445d98e4ee12ad6f5bcfc6`  
		Last Modified: Tue, 15 Dec 2026 19:36:31 GMT  
		Size: 54.8 MB (54822680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26eef76614909385cc55c1c3b02ce4580be775254b601e1002cc4f7dc1e62c39`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:70d5021879bb8767d977ab5e4ddad91cc4d16fcdaab6dde834d2f4e81f10e134
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da965eb1f2e8edd6f1871b18828355d54b369c8fd2b733c04ea0c52b0fc323d4`

```dockerfile
```

-	Layers:
	-	`sha256:8969779e45058992bc64fe36506e90199157c1e0ac214a045ea8fc29c2ec4380`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 14.5 KB (14517 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2` - linux; arm64 variant v8

```console
$ docker pull nim@sha256:c23537f41dcd4e2f1c12c42a5d7f82eb7bac49534cfd3b1e1d1c4b2c51e57bbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.2 MB (188218843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f97ed2e7b7dc389c1693c5da2841a0b0ed1e7c3ae9b0f57cd5739dc2e94c5b1c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:26 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:26 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:30 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:30 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:30 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:072ce62bfe9c89941222d6f0f1c5f303a1e3418de371d39e5ab12e19dff1f90d`  
		Last Modified: Sat, 19 Dec 2026 02:18:47 GMT  
		Size: 113.6 MB (113639319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d564ba9817f092e34bad89e51fdc3e5aa84588663e70f1cd4a339841364ffa`  
		Last Modified: Sat, 19 Dec 2026 02:18:46 GMT  
		Size: 46.4 MB (46425246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68806b1654348455dd4c778650b8e83a631b61070aa5e85715aa4e0ae2072660`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:297f06e48ea7d0e2e060bd6a91aa10812e6214fda019e9cd802fa0e613bc5a85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4989f144b53c09b1977c6ad30755e6aaf8a499c8ac242a4b408a6f8c5af433c5`

```dockerfile
```

-	Layers:
	-	`sha256:b5865aa65b0a08b74078d8b01838f14f81cd312eff26bd9dd7b4486c1f5e9883`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 14.5 KB (14549 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2` - linux; 386

```console
$ docker pull nim@sha256:e696484a0f855a87bf957028398cd9fa7800c77b5afb902567b0dba29d63155c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.3 MB (204301710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba393a19f517519140a64330fb7fac0a088bcae640c61879c0704d51adc21bd7`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:47 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:47 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c5db10fa4db991e96786cb07365fe7db12e39ca9601ae6cd363706becb6ffb`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 124.1 MB (124132734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efd7e87b102bf71f0d7a0661595ec2064643903f6981905b37d8a19b8ea157e4`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 50.9 MB (50929601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59ae3efd5ac905ca289b109b0b5e3d4c4195d3ca0ea0b4d3e15a1762371ee06c`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:f21ee1511a7e463224cda66fe44ce3982d344c7e19c113085d85e234ea26fe1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3846861cb2c29f640d1d4be54fed34d49ad1164670785894bcf3c3cc6534879c`

```dockerfile
```

-	Layers:
	-	`sha256:dd2ce96bffd3582d248aaebcb1550c2029476d576340d99655e243663bdba955`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.2`

```console
$ docker pull nim@sha256:e1eb00a3873ddac9f120c51dd2c348a6a132a9c75f019ac2d18a2b350bc76b3f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `nim:2.2` - linux; amd64

```console
$ docker pull nim@sha256:482111ea5fdcf4c2fdaf02be1d5428e9b27f7176f687a60ebc9af6f88c0dd331
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **179.7 MB (179659467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0331d4230cbfcdebe5bd1c35417a49e9b20e3991a3327f8f68ab512dd493a7b9`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:18:11 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:11 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:18:11 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:11 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:11 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:18:13 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:18:13 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:18:13 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c2f7dee2f82ff849415f2eebbcfa5ce150f5ddf50b29be0d7a22e32b440a1a7`  
		Last Modified: Tue, 24 Nov 2026 04:18:30 GMT  
		Size: 119.6 MB (119558388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9247be4bb6330ac70e71eb1c5a078751b52e9a49b1143fc5d34bec6601edd213`  
		Last Modified: Tue, 24 Nov 2026 04:18:28 GMT  
		Size: 31.9 MB (31852957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e62e79026796fb16c01c48682cfd41ea6d746005fd52cdcb2968d51fb8eb7bd2`  
		Last Modified: Tue, 24 Nov 2026 04:18:27 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:786506c86981df46aa640765f9373148c98f3cf6270223217fe1b0f61d19602d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a9294c9cf576b01428c0284b383553c04091eaeb6ea4e8d042377b9599d986d`

```dockerfile
```

-	Layers:
	-	`sha256:e1d32f66d8c648a8dcd7a2af8d1669ae890bce1d69591313f2d3ff7c10c9a8d1`  
		Last Modified: Tue, 24 Nov 2026 04:18:27 GMT  
		Size: 13.9 KB (13874 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2` - linux; arm variant v7

```console
$ docker pull nim@sha256:daa50c0f8c49c2d290fb02a3ce55672f57d5f5d8f4bd045616bb6ef31cb5298a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.4 MB (145384691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:226d164dd5fad8d18b6cf479c63c98812f823f7552150241ec9cb03c057a17ce`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:22:32 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:22:32 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:22:32 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:22:32 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:22:32 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:22:35 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:22:35 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:22:35 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edf8455d6f6d4d81003022b7c6b106b3b2f7c27c33b4014a83479a8443e873fc`  
		Last Modified: Tue, 24 Nov 2026 04:22:50 GMT  
		Size: 89.0 MB (89010474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c292b687306afccedaf395b32fe77883a6ce126c5c8ec65015ced1d8c93a7d25`  
		Last Modified: Tue, 24 Nov 2026 04:22:48 GMT  
		Size: 32.4 MB (32412723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504ed9f687739c019438984caf6f0aab91db204fe3ac0299dac11c6f17819d00`  
		Last Modified: Tue, 24 Nov 2026 04:22:47 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:89c6467345d24d34ebe5a087db9817efa26c5887324c1786a2aa54b7138baf4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9193edeae1f85ae2e408adcf65c123b39b1ab1920e77fd05ea688a71344f7d4`

```dockerfile
```

-	Layers:
	-	`sha256:aee708ff4522aead88fb042fca214b5942f8da01b1fec03d664bbc56b4f8e1f2`  
		Last Modified: Tue, 24 Nov 2026 04:22:47 GMT  
		Size: 13.9 KB (13947 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2` - linux; arm64 variant v8

```console
$ docker pull nim@sha256:7582152e25b519b3c6218fb793370f5d3ca32173ca3b3d6fa4038edd7d567349
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.0 MB (173004176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8fbffd4b76f6fa9007d536350437cb415131bf9f1be20ad15cec570a719aeda`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:38 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:38 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:18:38 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:38 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:38 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:41 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:41 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:41 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810dc3d4ebefdcbe8965734da96b52ca79960af9ffe50b74566c00c1324199c0`  
		Last Modified: Sat, 19 Dec 2026 02:18:58 GMT  
		Size: 113.6 MB (113639403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52720011235a505abe8a1443d8e496824a9001d64d4feed70bd4bf0e2bcaec07`  
		Last Modified: Sat, 19 Dec 2026 02:18:56 GMT  
		Size: 31.2 MB (31210494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acd49b05545c5bce5c62110015b2018925ce52ec93d3bd9469f71dbd0482bafe`  
		Last Modified: Sat, 19 Dec 2026 02:18:55 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:30acd3822bd2d04fc0a269ed81ec4da96fbbb8c9263af7963460a47144b2b0cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 KB (13969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37bd93a5d57be4c70b2725780db8656b17d2a7e137848030973a869390ba63b9`

```dockerfile
```

-	Layers:
	-	`sha256:fc684a210d657416bd49769c4d3bad390681ffb42c3c4a82f5b03e7cc10d1a44`  
		Last Modified: Sat, 19 Dec 2026 02:18:55 GMT  
		Size: 14.0 KB (13969 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2` - linux; 386

```console
$ docker pull nim@sha256:2e2499db8067080e29f7238f127d6a5a5570006ea200dce9f7d1df46c990fc3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.4 MB (181392996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16746674788e4b48d974ab031c8e75e4155b01e9076520dca9e3054b0d4a63be`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:15:56 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:15:56 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:15:56 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:15:56 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:15:56 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:16:02 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:16:02 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:16:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afb7f2e60169653a7d45e540ee7359d5b95428499b1334412709895f3c44735a`  
		Last Modified: Tue, 24 Nov 2026 04:16:19 GMT  
		Size: 118.6 MB (118558820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b9a82b40ec6fde96e7e2783bd7df6278d619a0b85f600f76b2cc98149128224`  
		Last Modified: Tue, 24 Nov 2026 04:16:17 GMT  
		Size: 33.6 MB (33594801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d5a57932a51515d1b2b96607e20f65e656a1b872d331ca86f3d026f059fe398`  
		Last Modified: Tue, 24 Nov 2026 04:16:16 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:3c67ea51d078cb1f05f9d6d684c74a9bda5eed8ecaa0b63bc54822b07dcd98bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.8 KB (13850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1a6f3a14cd94f381879d509045689a20179a0b603125c4297755438437de355`

```dockerfile
```

-	Layers:
	-	`sha256:0fcd8cc9f2eaf16b33c72866aaba80a243004b0856befbcdf8ba7786b1951234`  
		Last Modified: Tue, 24 Nov 2026 04:16:16 GMT  
		Size: 13.8 KB (13850 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.2.14`

```console
$ docker pull nim@sha256:e1eb00a3873ddac9f120c51dd2c348a6a132a9c75f019ac2d18a2b350bc76b3f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `nim:2.2.14` - linux; amd64

```console
$ docker pull nim@sha256:482111ea5fdcf4c2fdaf02be1d5428e9b27f7176f687a60ebc9af6f88c0dd331
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **179.7 MB (179659467 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0331d4230cbfcdebe5bd1c35417a49e9b20e3991a3327f8f68ab512dd493a7b9`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:18:11 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:11 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:18:11 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:11 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:11 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:18:13 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:18:13 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:18:13 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c2f7dee2f82ff849415f2eebbcfa5ce150f5ddf50b29be0d7a22e32b440a1a7`  
		Last Modified: Tue, 24 Nov 2026 04:18:30 GMT  
		Size: 119.6 MB (119558388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9247be4bb6330ac70e71eb1c5a078751b52e9a49b1143fc5d34bec6601edd213`  
		Last Modified: Tue, 24 Nov 2026 04:18:28 GMT  
		Size: 31.9 MB (31852957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e62e79026796fb16c01c48682cfd41ea6d746005fd52cdcb2968d51fb8eb7bd2`  
		Last Modified: Tue, 24 Nov 2026 04:18:27 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:786506c86981df46aa640765f9373148c98f3cf6270223217fe1b0f61d19602d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a9294c9cf576b01428c0284b383553c04091eaeb6ea4e8d042377b9599d986d`

```dockerfile
```

-	Layers:
	-	`sha256:e1d32f66d8c648a8dcd7a2af8d1669ae890bce1d69591313f2d3ff7c10c9a8d1`  
		Last Modified: Tue, 24 Nov 2026 04:18:27 GMT  
		Size: 13.9 KB (13874 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2.14` - linux; arm variant v7

```console
$ docker pull nim@sha256:daa50c0f8c49c2d290fb02a3ce55672f57d5f5d8f4bd045616bb6ef31cb5298a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.4 MB (145384691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:226d164dd5fad8d18b6cf479c63c98812f823f7552150241ec9cb03c057a17ce`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:22:32 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:22:32 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:22:32 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:22:32 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:22:32 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:22:35 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:22:35 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:22:35 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edf8455d6f6d4d81003022b7c6b106b3b2f7c27c33b4014a83479a8443e873fc`  
		Last Modified: Tue, 24 Nov 2026 04:22:50 GMT  
		Size: 89.0 MB (89010474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c292b687306afccedaf395b32fe77883a6ce126c5c8ec65015ced1d8c93a7d25`  
		Last Modified: Tue, 24 Nov 2026 04:22:48 GMT  
		Size: 32.4 MB (32412723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504ed9f687739c019438984caf6f0aab91db204fe3ac0299dac11c6f17819d00`  
		Last Modified: Tue, 24 Nov 2026 04:22:47 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:89c6467345d24d34ebe5a087db9817efa26c5887324c1786a2aa54b7138baf4d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9193edeae1f85ae2e408adcf65c123b39b1ab1920e77fd05ea688a71344f7d4`

```dockerfile
```

-	Layers:
	-	`sha256:aee708ff4522aead88fb042fca214b5942f8da01b1fec03d664bbc56b4f8e1f2`  
		Last Modified: Tue, 24 Nov 2026 04:22:47 GMT  
		Size: 13.9 KB (13947 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2.14` - linux; arm64 variant v8

```console
$ docker pull nim@sha256:7582152e25b519b3c6218fb793370f5d3ca32173ca3b3d6fa4038edd7d567349
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.0 MB (173004176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8fbffd4b76f6fa9007d536350437cb415131bf9f1be20ad15cec570a719aeda`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:38 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:38 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:18:38 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:38 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:38 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:41 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:41 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:41 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:810dc3d4ebefdcbe8965734da96b52ca79960af9ffe50b74566c00c1324199c0`  
		Last Modified: Sat, 19 Dec 2026 02:18:58 GMT  
		Size: 113.6 MB (113639403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52720011235a505abe8a1443d8e496824a9001d64d4feed70bd4bf0e2bcaec07`  
		Last Modified: Sat, 19 Dec 2026 02:18:56 GMT  
		Size: 31.2 MB (31210494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acd49b05545c5bce5c62110015b2018925ce52ec93d3bd9469f71dbd0482bafe`  
		Last Modified: Sat, 19 Dec 2026 02:18:55 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:30acd3822bd2d04fc0a269ed81ec4da96fbbb8c9263af7963460a47144b2b0cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 KB (13969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37bd93a5d57be4c70b2725780db8656b17d2a7e137848030973a869390ba63b9`

```dockerfile
```

-	Layers:
	-	`sha256:fc684a210d657416bd49769c4d3bad390681ffb42c3c4a82f5b03e7cc10d1a44`  
		Last Modified: Sat, 19 Dec 2026 02:18:55 GMT  
		Size: 14.0 KB (13969 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2.14` - linux; 386

```console
$ docker pull nim@sha256:2e2499db8067080e29f7238f127d6a5a5570006ea200dce9f7d1df46c990fc3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.4 MB (181392996 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16746674788e4b48d974ab031c8e75e4155b01e9076520dca9e3054b0d4a63be`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:15:56 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:15:56 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:15:56 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:15:56 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:15:56 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:16:02 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:16:02 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:16:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afb7f2e60169653a7d45e540ee7359d5b95428499b1334412709895f3c44735a`  
		Last Modified: Tue, 24 Nov 2026 04:16:19 GMT  
		Size: 118.6 MB (118558820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b9a82b40ec6fde96e7e2783bd7df6278d619a0b85f600f76b2cc98149128224`  
		Last Modified: Tue, 24 Nov 2026 04:16:17 GMT  
		Size: 33.6 MB (33594801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d5a57932a51515d1b2b96607e20f65e656a1b872d331ca86f3d026f059fe398`  
		Last Modified: Tue, 24 Nov 2026 04:16:16 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:3c67ea51d078cb1f05f9d6d684c74a9bda5eed8ecaa0b63bc54822b07dcd98bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.8 KB (13850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1a6f3a14cd94f381879d509045689a20179a0b603125c4297755438437de355`

```dockerfile
```

-	Layers:
	-	`sha256:0fcd8cc9f2eaf16b33c72866aaba80a243004b0856befbcdf8ba7786b1951234`  
		Last Modified: Tue, 24 Nov 2026 04:16:16 GMT  
		Size: 13.8 KB (13850 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.4`

```console
$ docker pull nim@sha256:0d8b72290e0dc92798e74cd61b3b0a305a56f87374ce09880c7da503cabad733
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `nim:2.4` - linux; amd64

```console
$ docker pull nim@sha256:e042a0311748919e15a88331bf74b90c05a2ba34b94c19794e3345f82d2c7d29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.6 MB (200554650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d6c12a571fb7ac05489d74ac6221704830eadc6c7510fb24f4d1d0a9241106`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:55 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:55 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:55 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbf9b0044e392f203bc61e262f42e7f22018824157a0ea188f59d8b36e8e0ee`  
		Last Modified: Tue, 15 Dec 2026 19:35:15 GMT  
		Size: 125.6 MB (125550745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c57d438f778e0c03b909246ba137e345f14368d821bb6b93c143e9061853cb`  
		Last Modified: Tue, 15 Dec 2026 19:35:13 GMT  
		Size: 46.8 MB (46755781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd114fd24c540fc09c291ea18c5ff52fd410da09ddc1896d5b3039bd2e1c8c12`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:be5562205f54c0ad49d239e6390d93fc8fb8ad32ed1cd32ce2038b7cfc3598da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5631d1a87fa61840986f8798afb07bfcf820e32e2a01be8eea715620ec8d0467`

```dockerfile
```

-	Layers:
	-	`sha256:a3707d7982f1874e69505b8fbf9d4100508a6dd3045babde6aff68d4589b6dc5`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4` - linux; arm variant v7

```console
$ docker pull nim@sha256:292038ff705dd0931f6d97dcef7ec06854b85d42f75cd6173b93d25ed0476965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.4 MB (172371458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8faf7b8bf07d464609f67eff5a4c401cf83c6490b095548a1c32e182f5de0bad`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:36:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:36:13 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:36:17 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:36:18 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:36:18 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce1e1380619f2fca23e0e2efc576fe084c4874111ecd180dd4ac87e0c1b1bec4`  
		Last Modified: Tue, 15 Dec 2026 19:36:32 GMT  
		Size: 93.6 MB (93587284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c350a22bc1056de9fb3c6b70e8154ff846145bd48c445d98e4ee12ad6f5bcfc6`  
		Last Modified: Tue, 15 Dec 2026 19:36:31 GMT  
		Size: 54.8 MB (54822680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26eef76614909385cc55c1c3b02ce4580be775254b601e1002cc4f7dc1e62c39`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:70d5021879bb8767d977ab5e4ddad91cc4d16fcdaab6dde834d2f4e81f10e134
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da965eb1f2e8edd6f1871b18828355d54b369c8fd2b733c04ea0c52b0fc323d4`

```dockerfile
```

-	Layers:
	-	`sha256:8969779e45058992bc64fe36506e90199157c1e0ac214a045ea8fc29c2ec4380`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 14.5 KB (14517 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4` - linux; arm64 variant v8

```console
$ docker pull nim@sha256:c23537f41dcd4e2f1c12c42a5d7f82eb7bac49534cfd3b1e1d1c4b2c51e57bbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.2 MB (188218843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f97ed2e7b7dc389c1693c5da2841a0b0ed1e7c3ae9b0f57cd5739dc2e94c5b1c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:26 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:26 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:30 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:30 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:30 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:072ce62bfe9c89941222d6f0f1c5f303a1e3418de371d39e5ab12e19dff1f90d`  
		Last Modified: Sat, 19 Dec 2026 02:18:47 GMT  
		Size: 113.6 MB (113639319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d564ba9817f092e34bad89e51fdc3e5aa84588663e70f1cd4a339841364ffa`  
		Last Modified: Sat, 19 Dec 2026 02:18:46 GMT  
		Size: 46.4 MB (46425246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68806b1654348455dd4c778650b8e83a631b61070aa5e85715aa4e0ae2072660`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:297f06e48ea7d0e2e060bd6a91aa10812e6214fda019e9cd802fa0e613bc5a85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4989f144b53c09b1977c6ad30755e6aaf8a499c8ac242a4b408a6f8c5af433c5`

```dockerfile
```

-	Layers:
	-	`sha256:b5865aa65b0a08b74078d8b01838f14f81cd312eff26bd9dd7b4486c1f5e9883`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 14.5 KB (14549 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4` - linux; 386

```console
$ docker pull nim@sha256:e696484a0f855a87bf957028398cd9fa7800c77b5afb902567b0dba29d63155c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.3 MB (204301710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba393a19f517519140a64330fb7fac0a088bcae640c61879c0704d51adc21bd7`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:47 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:47 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c5db10fa4db991e96786cb07365fe7db12e39ca9601ae6cd363706becb6ffb`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 124.1 MB (124132734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efd7e87b102bf71f0d7a0661595ec2064643903f6981905b37d8a19b8ea157e4`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 50.9 MB (50929601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59ae3efd5ac905ca289b109b0b5e3d4c4195d3ca0ea0b4d3e15a1762371ee06c`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:f21ee1511a7e463224cda66fe44ce3982d344c7e19c113085d85e234ea26fe1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3846861cb2c29f640d1d4be54fed34d49ad1164670785894bcf3c3cc6534879c`

```dockerfile
```

-	Layers:
	-	`sha256:dd2ce96bffd3582d248aaebcb1550c2029476d576340d99655e243663bdba955`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.4.2`

```console
$ docker pull nim@sha256:6cd3c389869bdc3ed17847df1507d5122ba1fcf05ad83d20c6fa01e0f0b02e64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `nim:2.4.2` - linux; amd64

```console
$ docker pull nim@sha256:b2ebd5185489531f2a26007060f9df599a0f1b6434787fda957cfcaaf345971c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **199.2 MB (199172798 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65cf6899c90ee360a10944ee39119949662fd62f315e958b1de2c353af2b603e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:51 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:51 GMT
ENV NIM_VERSION=2.4.2
# Tue, 15 Dec 2026 19:34:51 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:51 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:51 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:54 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:54 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:54 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df311cb9f9e9eaa941b83215e697b51267948973dd0d69fa386d2f7a401de433`  
		Last Modified: Tue, 15 Dec 2026 19:35:14 GMT  
		Size: 125.6 MB (125550792 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcaa20d5b4eceb42b2db9238d5cdf389e54f0843ceb5767dbac4967c863d6bba`  
		Last Modified: Tue, 15 Dec 2026 19:35:12 GMT  
		Size: 45.4 MB (45373883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4adb86cebf5ff3d5bc239ac364eec171051eff5164fb9b81491be550fedc1be6`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:992a18c686acb147dbfa12a407cd860c8d6b8ce93c9a0ffa1fa12aecf87587f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.6 KB (13570 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f24f6b7ea70d233a4afed69346d0a4650e2c7ecdb20336298cc466e3436ef70e`

```dockerfile
```

-	Layers:
	-	`sha256:ca50b30145d24731a03c3aa49336a67cb03db398ed59f28f24a8063a9966c7e9`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 13.6 KB (13570 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.2` - linux; arm variant v7

```console
$ docker pull nim@sha256:ebe51b2b2f5f0edfb4e793ccaf0ef8709b3e041a423fb3e41f033cb355d99bca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **170.9 MB (170887196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85d8840faa8e03303612105b0d20d3f29b74dceb5a1dec650e98dce2606711b9`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:36:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:36:13 GMT
ENV NIM_VERSION=2.4.2
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:36:17 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:36:17 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:36:17 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6a5e2b92dcd0a6c3d9a87da11eb10ef64639b00183b01b226c523ecbe58b9d4`  
		Last Modified: Tue, 15 Dec 2026 19:36:31 GMT  
		Size: 93.6 MB (93587396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34717289f54e6601083acb32f975eaed7ad9b15ec90e9b1a86af4613ed6be2b7`  
		Last Modified: Tue, 15 Dec 2026 19:36:30 GMT  
		Size: 53.3 MB (53338307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f78c73a30ae703cad8f137ff1696d59149ca67c67796f2703261758ff366ccd`  
		Last Modified: Tue, 15 Dec 2026 19:36:28 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:6b8520f35563c50b858db339da75cf7b65667b2c77cad61c387b06027a651ab0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.6 KB (13635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a379356d02583903826addd95a8d08fa2ab28999837545f8c7a7a2263d312882`

```dockerfile
```

-	Layers:
	-	`sha256:24c4b43a8b6d131660eaf0e675a6d67702a2f8e4d180e3e77e6095d874f7b4b3`  
		Last Modified: Tue, 15 Dec 2026 19:36:28 GMT  
		Size: 13.6 KB (13635 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.2` - linux; arm64 variant v8

```console
$ docker pull nim@sha256:8fc9bf2e857033f991f242708b0b5d62e113da5f50974b22573bc31c6e2ec9c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **186.8 MB (186846665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31424cab35a69643483024d8c15d694f592696925a7b8b74917651a52d985a25`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:13:16 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:13:16 GMT
ENV NIM_VERSION=2.4.2
# Sat, 19 Dec 2026 02:13:16 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:13:16 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:13:16 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:13:19 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:13:19 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:13:19 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3359479ab84ce3acdd0487a801cd9570983b5916e43ada428b9c799e81aa70a`  
		Last Modified: Sat, 19 Dec 2026 02:13:37 GMT  
		Size: 113.6 MB (113639192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5f6c7907e4e3d4f557f6ffdcfc0f007f325eed6841feaca158452b359f6c1e0`  
		Last Modified: Sat, 19 Dec 2026 02:13:36 GMT  
		Size: 45.1 MB (45053195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea7b785301d7121002eeab6be47d7e204399aed7739cb7fb3c63ab78fecf932`  
		Last Modified: Sat, 19 Dec 2026 02:13:34 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:1e88447b6220f361f72e515a137cef21f790c767ea147c1e7e1c4d48e19147f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.7 KB (13653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcb8733fb0f6a07dc7d524f7cb3fa5140ec18a6826b1bca3a2c19284bde91ae1`

```dockerfile
```

-	Layers:
	-	`sha256:af6daa587154662e2962c59b07d0059776406b95f7a9778c654b18dfe6ffb72d`  
		Last Modified: Sat, 19 Dec 2026 02:13:34 GMT  
		Size: 13.7 KB (13653 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.2` - linux; 386

```console
$ docker pull nim@sha256:fb0048247dd74fc8645656cd96a97dedea251c092d9bbae3c772259e1ea7aa1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.9 MB (202860583 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ce7b9cf689cd120f36a7dc3ab48cf2f3ba9564b1bacd67c64aef824e1f0a191`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:49 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:49 GMT
ENV NIM_VERSION=2.4.2
# Tue, 15 Dec 2026 19:34:49 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:49 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:49 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:53 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:54 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:54 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e031ab5eb2c72c8feacf12c3bb665911198c67979522fe418958e533ee4f934`  
		Last Modified: Tue, 15 Dec 2026 19:35:13 GMT  
		Size: 124.1 MB (124132734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58029343375f33f5c535f8963e8af0ab5e4462bf0388864873a0409d55403831`  
		Last Modified: Tue, 15 Dec 2026 19:35:12 GMT  
		Size: 49.5 MB (49488474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4adb86cebf5ff3d5bc239ac364eec171051eff5164fb9b81491be550fedc1be6`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:555042e8ba9cca42ed342ee18c31bd8f0f03f97d6036ecfff3016a1d01f00a04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.6 KB (13550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a91458ba84d2638181042c16fd689348d593640d5227cf74a5ec625434e5f6e`

```dockerfile
```

-	Layers:
	-	`sha256:1e2910078888e34607dd982c67f917c9b3c83369122ac8f27fc2332e3a1f8c0d`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 13.6 KB (13550 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.4.4`

```console
$ docker pull nim@sha256:0d8b72290e0dc92798e74cd61b3b0a305a56f87374ce09880c7da503cabad733
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `nim:2.4.4` - linux; amd64

```console
$ docker pull nim@sha256:e042a0311748919e15a88331bf74b90c05a2ba34b94c19794e3345f82d2c7d29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.6 MB (200554650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d6c12a571fb7ac05489d74ac6221704830eadc6c7510fb24f4d1d0a9241106`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:55 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:55 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:55 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbf9b0044e392f203bc61e262f42e7f22018824157a0ea188f59d8b36e8e0ee`  
		Last Modified: Tue, 15 Dec 2026 19:35:15 GMT  
		Size: 125.6 MB (125550745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c57d438f778e0c03b909246ba137e345f14368d821bb6b93c143e9061853cb`  
		Last Modified: Tue, 15 Dec 2026 19:35:13 GMT  
		Size: 46.8 MB (46755781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd114fd24c540fc09c291ea18c5ff52fd410da09ddc1896d5b3039bd2e1c8c12`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:be5562205f54c0ad49d239e6390d93fc8fb8ad32ed1cd32ce2038b7cfc3598da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5631d1a87fa61840986f8798afb07bfcf820e32e2a01be8eea715620ec8d0467`

```dockerfile
```

-	Layers:
	-	`sha256:a3707d7982f1874e69505b8fbf9d4100508a6dd3045babde6aff68d4589b6dc5`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.4` - linux; arm variant v7

```console
$ docker pull nim@sha256:292038ff705dd0931f6d97dcef7ec06854b85d42f75cd6173b93d25ed0476965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.4 MB (172371458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8faf7b8bf07d464609f67eff5a4c401cf83c6490b095548a1c32e182f5de0bad`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:36:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:36:13 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:36:17 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:36:18 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:36:18 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce1e1380619f2fca23e0e2efc576fe084c4874111ecd180dd4ac87e0c1b1bec4`  
		Last Modified: Tue, 15 Dec 2026 19:36:32 GMT  
		Size: 93.6 MB (93587284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c350a22bc1056de9fb3c6b70e8154ff846145bd48c445d98e4ee12ad6f5bcfc6`  
		Last Modified: Tue, 15 Dec 2026 19:36:31 GMT  
		Size: 54.8 MB (54822680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26eef76614909385cc55c1c3b02ce4580be775254b601e1002cc4f7dc1e62c39`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:70d5021879bb8767d977ab5e4ddad91cc4d16fcdaab6dde834d2f4e81f10e134
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da965eb1f2e8edd6f1871b18828355d54b369c8fd2b733c04ea0c52b0fc323d4`

```dockerfile
```

-	Layers:
	-	`sha256:8969779e45058992bc64fe36506e90199157c1e0ac214a045ea8fc29c2ec4380`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 14.5 KB (14517 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.4` - linux; arm64 variant v8

```console
$ docker pull nim@sha256:c23537f41dcd4e2f1c12c42a5d7f82eb7bac49534cfd3b1e1d1c4b2c51e57bbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.2 MB (188218843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f97ed2e7b7dc389c1693c5da2841a0b0ed1e7c3ae9b0f57cd5739dc2e94c5b1c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:26 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:26 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:30 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:30 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:30 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:072ce62bfe9c89941222d6f0f1c5f303a1e3418de371d39e5ab12e19dff1f90d`  
		Last Modified: Sat, 19 Dec 2026 02:18:47 GMT  
		Size: 113.6 MB (113639319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d564ba9817f092e34bad89e51fdc3e5aa84588663e70f1cd4a339841364ffa`  
		Last Modified: Sat, 19 Dec 2026 02:18:46 GMT  
		Size: 46.4 MB (46425246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68806b1654348455dd4c778650b8e83a631b61070aa5e85715aa4e0ae2072660`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:297f06e48ea7d0e2e060bd6a91aa10812e6214fda019e9cd802fa0e613bc5a85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4989f144b53c09b1977c6ad30755e6aaf8a499c8ac242a4b408a6f8c5af433c5`

```dockerfile
```

-	Layers:
	-	`sha256:b5865aa65b0a08b74078d8b01838f14f81cd312eff26bd9dd7b4486c1f5e9883`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 14.5 KB (14549 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.4` - linux; 386

```console
$ docker pull nim@sha256:e696484a0f855a87bf957028398cd9fa7800c77b5afb902567b0dba29d63155c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.3 MB (204301710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba393a19f517519140a64330fb7fac0a088bcae640c61879c0704d51adc21bd7`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:47 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:47 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c5db10fa4db991e96786cb07365fe7db12e39ca9601ae6cd363706becb6ffb`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 124.1 MB (124132734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efd7e87b102bf71f0d7a0661595ec2064643903f6981905b37d8a19b8ea157e4`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 50.9 MB (50929601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59ae3efd5ac905ca289b109b0b5e3d4c4195d3ca0ea0b4d3e15a1762371ee06c`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:f21ee1511a7e463224cda66fe44ce3982d344c7e19c113085d85e234ea26fe1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3846861cb2c29f640d1d4be54fed34d49ad1164670785894bcf3c3cc6534879c`

```dockerfile
```

-	Layers:
	-	`sha256:dd2ce96bffd3582d248aaebcb1550c2029476d576340d99655e243663bdba955`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:latest`

```console
$ docker pull nim@sha256:0d8b72290e0dc92798e74cd61b3b0a305a56f87374ce09880c7da503cabad733
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `nim:latest` - linux; amd64

```console
$ docker pull nim@sha256:e042a0311748919e15a88331bf74b90c05a2ba34b94c19794e3345f82d2c7d29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.6 MB (200554650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d6c12a571fb7ac05489d74ac6221704830eadc6c7510fb24f4d1d0a9241106`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:55 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:55 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:55 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbf9b0044e392f203bc61e262f42e7f22018824157a0ea188f59d8b36e8e0ee`  
		Last Modified: Tue, 15 Dec 2026 19:35:15 GMT  
		Size: 125.6 MB (125550745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4c57d438f778e0c03b909246ba137e345f14368d821bb6b93c143e9061853cb`  
		Last Modified: Tue, 15 Dec 2026 19:35:13 GMT  
		Size: 46.8 MB (46755781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd114fd24c540fc09c291ea18c5ff52fd410da09ddc1896d5b3039bd2e1c8c12`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:be5562205f54c0ad49d239e6390d93fc8fb8ad32ed1cd32ce2038b7cfc3598da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5631d1a87fa61840986f8798afb07bfcf820e32e2a01be8eea715620ec8d0467`

```dockerfile
```

-	Layers:
	-	`sha256:a3707d7982f1874e69505b8fbf9d4100508a6dd3045babde6aff68d4589b6dc5`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:latest` - linux; arm variant v7

```console
$ docker pull nim@sha256:292038ff705dd0931f6d97dcef7ec06854b85d42f75cd6173b93d25ed0476965
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.4 MB (172371458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8faf7b8bf07d464609f67eff5a4c401cf83c6490b095548a1c32e182f5de0bad`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:36:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:36:13 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:36:13 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:36:17 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:36:18 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:36:18 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce1e1380619f2fca23e0e2efc576fe084c4874111ecd180dd4ac87e0c1b1bec4`  
		Last Modified: Tue, 15 Dec 2026 19:36:32 GMT  
		Size: 93.6 MB (93587284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c350a22bc1056de9fb3c6b70e8154ff846145bd48c445d98e4ee12ad6f5bcfc6`  
		Last Modified: Tue, 15 Dec 2026 19:36:31 GMT  
		Size: 54.8 MB (54822680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26eef76614909385cc55c1c3b02ce4580be775254b601e1002cc4f7dc1e62c39`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:70d5021879bb8767d977ab5e4ddad91cc4d16fcdaab6dde834d2f4e81f10e134
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14517 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da965eb1f2e8edd6f1871b18828355d54b369c8fd2b733c04ea0c52b0fc323d4`

```dockerfile
```

-	Layers:
	-	`sha256:8969779e45058992bc64fe36506e90199157c1e0ac214a045ea8fc29c2ec4380`  
		Last Modified: Tue, 15 Dec 2026 19:36:29 GMT  
		Size: 14.5 KB (14517 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:latest` - linux; arm64 variant v8

```console
$ docker pull nim@sha256:c23537f41dcd4e2f1c12c42a5d7f82eb7bac49534cfd3b1e1d1c4b2c51e57bbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **188.2 MB (188218843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f97ed2e7b7dc389c1693c5da2841a0b0ed1e7c3ae9b0f57cd5739dc2e94c5b1c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:26 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:26 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:26 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:30 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:30 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:30 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:072ce62bfe9c89941222d6f0f1c5f303a1e3418de371d39e5ab12e19dff1f90d`  
		Last Modified: Sat, 19 Dec 2026 02:18:47 GMT  
		Size: 113.6 MB (113639319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d564ba9817f092e34bad89e51fdc3e5aa84588663e70f1cd4a339841364ffa`  
		Last Modified: Sat, 19 Dec 2026 02:18:46 GMT  
		Size: 46.4 MB (46425246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68806b1654348455dd4c778650b8e83a631b61070aa5e85715aa4e0ae2072660`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:297f06e48ea7d0e2e060bd6a91aa10812e6214fda019e9cd802fa0e613bc5a85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4989f144b53c09b1977c6ad30755e6aaf8a499c8ac242a4b408a6f8c5af433c5`

```dockerfile
```

-	Layers:
	-	`sha256:b5865aa65b0a08b74078d8b01838f14f81cd312eff26bd9dd7b4486c1f5e9883`  
		Last Modified: Sat, 19 Dec 2026 02:18:44 GMT  
		Size: 14.5 KB (14549 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:latest` - linux; 386

```console
$ docker pull nim@sha256:e696484a0f855a87bf957028398cd9fa7800c77b5afb902567b0dba29d63155c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.3 MB (204301710 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba393a19f517519140a64330fb7fac0a088bcae640c61879c0704d51adc21bd7`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:34:47 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:34:47 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:34:47 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:34:52 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:34:52 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:34:52 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94c5db10fa4db991e96786cb07365fe7db12e39ca9601ae6cd363706becb6ffb`  
		Last Modified: Tue, 15 Dec 2026 19:35:11 GMT  
		Size: 124.1 MB (124132734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efd7e87b102bf71f0d7a0661595ec2064643903f6981905b37d8a19b8ea157e4`  
		Last Modified: Tue, 15 Dec 2026 19:35:10 GMT  
		Size: 50.9 MB (50929601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59ae3efd5ac905ca289b109b0b5e3d4c4195d3ca0ea0b4d3e15a1762371ee06c`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:f21ee1511a7e463224cda66fe44ce3982d344c7e19c113085d85e234ea26fe1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3846861cb2c29f640d1d4be54fed34d49ad1164670785894bcf3c3cc6534879c`

```dockerfile
```

-	Layers:
	-	`sha256:dd2ce96bffd3582d248aaebcb1550c2029476d576340d99655e243663bdba955`  
		Last Modified: Tue, 15 Dec 2026 19:35:08 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json
