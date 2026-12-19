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
