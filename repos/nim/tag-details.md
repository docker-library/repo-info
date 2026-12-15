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
$ docker pull nim@sha256:fece93b7805d57dae4051ffa99683b5c7254e28b6003c523438e44565d1f7c23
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
$ docker pull nim@sha256:3ae5f65a2c34ac8f31cc26164b878829390135636b65b3ae17d4316fcbacac00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.2 MB (194183803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8ed97c13469226eb324cea78bbbc12375b14d6f5dda81404cfa00b058f28675`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:35:01 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:35:01 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:35:05 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:35:05 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:35:05 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04da104eb2ec5c77ca043a8291194dd286e73739c19cb12c768926902459bda9`  
		Last Modified: Tue, 15 Dec 2026 19:35:24 GMT  
		Size: 119.6 MB (119614042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e60e5a648e3f356e98c0c7dd65f3ea6b012e3df422100d352543b5f6263acc`  
		Last Modified: Tue, 15 Dec 2026 19:35:22 GMT  
		Size: 46.4 MB (46425294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c57ac3ddfacbe1c5e7a6774efaba35cd15d35fdc5762a3a55ea23b0cbc09bf53`  
		Last Modified: Tue, 15 Dec 2026 19:35:20 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:66706da8629c7ccb1ee617e951efded5cfaba57c252deff4395e21790ddaa7f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14693a5a42586114025a49d55c9e7820d14c00ffb23140b39a3538e01278c271`

```dockerfile
```

-	Layers:
	-	`sha256:f99863ba9c512082d34e08c26d339f1f1c2d8f6bd562a6429c149fe76a81209a`  
		Last Modified: Tue, 15 Dec 2026 19:35:21 GMT  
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
$ docker pull nim@sha256:16119a73cd72160258e3a20b2ec1626fba96b7ec2e06455d516529d6b5c6c53b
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
$ docker pull nim@sha256:795f9e9695bdeadd5a7f8e0c63c28e80605e52d8947e230ca2e4351fa84d5564
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.0 MB (172992993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53b637267da6ea4c6afb0fd093dfdc729bb785a75a340461acef8e8e35d81d4b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:18:35 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:35 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:18:35 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:35 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:35 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:18:37 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:18:37 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:18:37 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4eb6f22e67652623fc8bd85031b6e0cd753243aa84cf8def89d562469113550`  
		Last Modified: Tue, 24 Nov 2026 04:18:55 GMT  
		Size: 113.6 MB (113638039 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d64935b1037c1eb7a8f662a66ec469a10a1b62cca25d798e33be2bdc5e906e6`  
		Last Modified: Tue, 24 Nov 2026 04:18:53 GMT  
		Size: 31.2 MB (31210486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2562e365edc1e3628aebb206db4f49feae4482d19b2bfafd74bf0cb18b6cb36a`  
		Last Modified: Tue, 24 Nov 2026 04:18:51 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:7119489388a7b1c9013c624d41d382f2a3593afd4026d423ffdf966605b4e4ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 KB (13969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0bb42e1779637dff68ebf2d84f28fc1bcc0d4ddae92b16ef2e046fc7f280b17`

```dockerfile
```

-	Layers:
	-	`sha256:983edc8d2010a4c316f728de65271b20d9d731d08396f4ae4f79cc4de5be6d8c`  
		Last Modified: Tue, 24 Nov 2026 04:18:51 GMT  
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
$ docker pull nim@sha256:16119a73cd72160258e3a20b2ec1626fba96b7ec2e06455d516529d6b5c6c53b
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
$ docker pull nim@sha256:795f9e9695bdeadd5a7f8e0c63c28e80605e52d8947e230ca2e4351fa84d5564
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **173.0 MB (172992993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53b637267da6ea4c6afb0fd093dfdc729bb785a75a340461acef8e8e35d81d4b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:18:35 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:18:35 GMT
ENV NIM_VERSION=2.2.14
# Tue, 24 Nov 2026 04:18:35 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:35 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 24 Nov 2026 04:18:35 GMT
WORKDIR /tmp
# Tue, 24 Nov 2026 04:18:37 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 24 Nov 2026 04:18:37 GMT
WORKDIR /usr/src/app
# Tue, 24 Nov 2026 04:18:37 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4eb6f22e67652623fc8bd85031b6e0cd753243aa84cf8def89d562469113550`  
		Last Modified: Tue, 24 Nov 2026 04:18:55 GMT  
		Size: 113.6 MB (113638039 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d64935b1037c1eb7a8f662a66ec469a10a1b62cca25d798e33be2bdc5e906e6`  
		Last Modified: Tue, 24 Nov 2026 04:18:53 GMT  
		Size: 31.2 MB (31210486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2562e365edc1e3628aebb206db4f49feae4482d19b2bfafd74bf0cb18b6cb36a`  
		Last Modified: Tue, 24 Nov 2026 04:18:51 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:7119489388a7b1c9013c624d41d382f2a3593afd4026d423ffdf966605b4e4ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.0 KB (13969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0bb42e1779637dff68ebf2d84f28fc1bcc0d4ddae92b16ef2e046fc7f280b17`

```dockerfile
```

-	Layers:
	-	`sha256:983edc8d2010a4c316f728de65271b20d9d731d08396f4ae4f79cc4de5be6d8c`  
		Last Modified: Tue, 24 Nov 2026 04:18:51 GMT  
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
$ docker pull nim@sha256:fece93b7805d57dae4051ffa99683b5c7254e28b6003c523438e44565d1f7c23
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
$ docker pull nim@sha256:3ae5f65a2c34ac8f31cc26164b878829390135636b65b3ae17d4316fcbacac00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.2 MB (194183803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8ed97c13469226eb324cea78bbbc12375b14d6f5dda81404cfa00b058f28675`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:35:01 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:35:01 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:35:05 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:35:05 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:35:05 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04da104eb2ec5c77ca043a8291194dd286e73739c19cb12c768926902459bda9`  
		Last Modified: Tue, 15 Dec 2026 19:35:24 GMT  
		Size: 119.6 MB (119614042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e60e5a648e3f356e98c0c7dd65f3ea6b012e3df422100d352543b5f6263acc`  
		Last Modified: Tue, 15 Dec 2026 19:35:22 GMT  
		Size: 46.4 MB (46425294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c57ac3ddfacbe1c5e7a6774efaba35cd15d35fdc5762a3a55ea23b0cbc09bf53`  
		Last Modified: Tue, 15 Dec 2026 19:35:20 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:66706da8629c7ccb1ee617e951efded5cfaba57c252deff4395e21790ddaa7f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14693a5a42586114025a49d55c9e7820d14c00ffb23140b39a3538e01278c271`

```dockerfile
```

-	Layers:
	-	`sha256:f99863ba9c512082d34e08c26d339f1f1c2d8f6bd562a6429c149fe76a81209a`  
		Last Modified: Tue, 15 Dec 2026 19:35:21 GMT  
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
$ docker pull nim@sha256:25cbe350d1b8ecf974b6070a31800e6cd15fb9a3747d1a97677f0f33fe143ecd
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
$ docker pull nim@sha256:a8dadfe7fe5093885ae24c0974f471e791e4ce933331f5a6f1acffc1ce8de9f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **192.8 MB (192811733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21c89ec270d632184311404c216fe12d4993ca8ab3d638ce405edad721c2556b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:35:01 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:35:01 GMT
ENV NIM_VERSION=2.4.2
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:35:04 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:35:04 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:35:04 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8734430dc7c1ff67cf3a15c2f0daf9ebb1270e7df67104ac062c2c2115007b9`  
		Last Modified: Tue, 15 Dec 2026 19:35:23 GMT  
		Size: 119.6 MB (119614070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c657d12ed213e925d36d6ec096b16ccef094497d0192c9100636bad1bef11d0d`  
		Last Modified: Tue, 15 Dec 2026 19:35:22 GMT  
		Size: 45.1 MB (45053195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7864e661b9a7f9101d23a190034c23cb317b7bb134904a3a0ffa330b729abed8`  
		Last Modified: Tue, 15 Dec 2026 19:35:20 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:f090a336e7933d39f2e09ba912d767eeb00954e8847079adc00cc7247a300bfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.7 KB (13652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b1971666cf73388b1f165ee5bf1f0a5478b31eed7a289e3607517b697e533b5`

```dockerfile
```

-	Layers:
	-	`sha256:a4b3ce01c75ac61fb9f686328e7cc79a33dbe28df63694f24b78332a16deb264`  
		Last Modified: Tue, 15 Dec 2026 19:35:20 GMT  
		Size: 13.7 KB (13652 bytes)  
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
$ docker pull nim@sha256:fece93b7805d57dae4051ffa99683b5c7254e28b6003c523438e44565d1f7c23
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
$ docker pull nim@sha256:3ae5f65a2c34ac8f31cc26164b878829390135636b65b3ae17d4316fcbacac00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.2 MB (194183803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8ed97c13469226eb324cea78bbbc12375b14d6f5dda81404cfa00b058f28675`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:35:01 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:35:01 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:35:05 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:35:05 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:35:05 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04da104eb2ec5c77ca043a8291194dd286e73739c19cb12c768926902459bda9`  
		Last Modified: Tue, 15 Dec 2026 19:35:24 GMT  
		Size: 119.6 MB (119614042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e60e5a648e3f356e98c0c7dd65f3ea6b012e3df422100d352543b5f6263acc`  
		Last Modified: Tue, 15 Dec 2026 19:35:22 GMT  
		Size: 46.4 MB (46425294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c57ac3ddfacbe1c5e7a6774efaba35cd15d35fdc5762a3a55ea23b0cbc09bf53`  
		Last Modified: Tue, 15 Dec 2026 19:35:20 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:66706da8629c7ccb1ee617e951efded5cfaba57c252deff4395e21790ddaa7f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14693a5a42586114025a49d55c9e7820d14c00ffb23140b39a3538e01278c271`

```dockerfile
```

-	Layers:
	-	`sha256:f99863ba9c512082d34e08c26d339f1f1c2d8f6bd562a6429c149fe76a81209a`  
		Last Modified: Tue, 15 Dec 2026 19:35:21 GMT  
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
$ docker pull nim@sha256:fece93b7805d57dae4051ffa99683b5c7254e28b6003c523438e44565d1f7c23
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
$ docker pull nim@sha256:3ae5f65a2c34ac8f31cc26164b878829390135636b65b3ae17d4316fcbacac00
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.2 MB (194183803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8ed97c13469226eb324cea78bbbc12375b14d6f5dda81404cfa00b058f28675`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 15 Dec 2026 19:35:01 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 19:35:01 GMT
ENV NIM_VERSION=2.4.4
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 19:35:01 GMT
WORKDIR /tmp
# Tue, 15 Dec 2026 19:35:05 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Tue, 15 Dec 2026 19:35:05 GMT
WORKDIR /usr/src/app
# Tue, 15 Dec 2026 19:35:05 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04da104eb2ec5c77ca043a8291194dd286e73739c19cb12c768926902459bda9`  
		Last Modified: Tue, 15 Dec 2026 19:35:24 GMT  
		Size: 119.6 MB (119614042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e60e5a648e3f356e98c0c7dd65f3ea6b012e3df422100d352543b5f6263acc`  
		Last Modified: Tue, 15 Dec 2026 19:35:22 GMT  
		Size: 46.4 MB (46425294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c57ac3ddfacbe1c5e7a6774efaba35cd15d35fdc5762a3a55ea23b0cbc09bf53`  
		Last Modified: Tue, 15 Dec 2026 19:35:20 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:66706da8629c7ccb1ee617e951efded5cfaba57c252deff4395e21790ddaa7f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14693a5a42586114025a49d55c9e7820d14c00ffb23140b39a3538e01278c271`

```dockerfile
```

-	Layers:
	-	`sha256:f99863ba9c512082d34e08c26d339f1f1c2d8f6bd562a6429c149fe76a81209a`  
		Last Modified: Tue, 15 Dec 2026 19:35:21 GMT  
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
