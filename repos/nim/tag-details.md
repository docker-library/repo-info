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
$ docker pull nim@sha256:fc897e65ebabb903bf93f72c5e63f3fe6d11b79ba95a75ab843310507a439321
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
$ docker pull nim@sha256:520a126de538ba614492e6a6fb9908966a923ba559d56a78a20ace1241b77d7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.6 MB (194566656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b7ec37a3c1c7ecec0656551f36877f19479b96610a7dabf9b63f8519e7b39fa`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:13 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:16 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:16 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:16 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bd2336f2e42732b406c87465cc04d9b0d5d8e77b4c4c1419f3e3f749c11e8c`  
		Last Modified: Sat, 19 Dec 2026 02:18:34 GMT  
		Size: 119.6 MB (119556913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3bd627be367c1944be0901b606b9866987a4e534d3b1042bae9b0ea158fe1fa`  
		Last Modified: Sat, 19 Dec 2026 02:18:33 GMT  
		Size: 46.8 MB (46755797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9b242708c5fa9d41af39df79cc3c29a464d1fa194dae4099b4ea84831dcff2`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:f7bc97e123ce6db4b72fdca2922e9e79179a87b3a3f48c778bd933dcdd6dca7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cc6b9d1a8586adf36f93194cfc6c5fced68eccc4190ff199559d6ec9e7ed614`

```dockerfile
```

-	Layers:
	-	`sha256:17fc9c1541859f8356e3f5468cd5063c9a416b74c76c7445dcd7d30a545bb84c`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2` - linux; arm variant v7

```console
$ docker pull nim@sha256:74fa4854f43d4faa9e9eee19af136aadff7ad097cddd296c8e54c30b21aaeead
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167798463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e60751b4d25337ef9d5e1cfeb389226edf7b7dbc4d63cc82ec1854fa3e08c6eb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:23:34 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:23:34 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:23:39 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:23:39 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:23:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c8fc83962246a29bcfbbc535803b10f724df4fa581b8484f2b108cd27e31d`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 89.0 MB (89010286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e116a33bac43afc4fc43cf9b6d43fe21d2413c915bb42ef3d5ef342ff05ed5b`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 54.8 MB (54822665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ec232607dbfd19052165abb1625e27a4e65a1a21e812c6c63e3a5c82525f2e3`  
		Last Modified: Sat, 19 Dec 2026 02:23:50 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:a6a74107198ae8d5a8b59580a0cb5002607de6802a723c6b31dcbf38eea2322f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0cce85658c013bb467bdb06ec90fb95043abf6bd094091954b1473f8f216b82`

```dockerfile
```

-	Layers:
	-	`sha256:651fd0e30288940e76ae8d3ea69952af8676dc1fbe9077f011fa72faeb283838`  
		Last Modified: Sat, 19 Dec 2026 02:23:49 GMT  
		Size: 14.5 KB (14518 bytes)  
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
$ docker pull nim@sha256:8a30c1ec0f2db3784072d33f5436c7bb224857c135534faf9e741897985a899b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.7 MB (198729639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e9964efe7b7e06229b4821d9877190c7c9f69a4db2044125d92dd3d943d09ee`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:58 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:58 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:16:02 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:16:02 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:16:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d1996b796b69d14b33d31b4f82c9214afdfd38e208014027bd5d3f227f01a3`  
		Last Modified: Sat, 19 Dec 2026 02:16:21 GMT  
		Size: 118.6 MB (118557316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7c6e15ebdae82cf4c704fb37622ecec7fbf512988a5bfa9b82a81cd2c28207`  
		Last Modified: Sat, 19 Dec 2026 02:16:19 GMT  
		Size: 50.9 MB (50929641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8961474261e42b595e053fad3b3acadbd76bb342ec8899033033f854139032ae`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2` - unknown; unknown

```console
$ docker pull nim@sha256:9f4d56e7adb465242fe1c520576f61f9efed02671f91967b07f00ba3dabf62e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e30e3e8006fe65f2b9a364c35b37f18264f43b815be6066b4fd4b7f1fc5cf0e6`

```dockerfile
```

-	Layers:
	-	`sha256:e2f63ee3312fb914c70a02dff61bd762b96fcce23aa8c076480edd5f0fd81ec4`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.2`

```console
$ docker pull nim@sha256:b5417f1000da5167acb88cae9f3f42803de3b9c8b2f4e16ceeee88a44ac0bf9d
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
$ docker pull nim@sha256:d0c49735d96e425276a0198264c0afd045a574938eac3682f84174bf2d5eba2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **179.7 MB (179663772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b48514baad283abcb468fa6a778dfe9c7f33102828ea9dac88c96c864fd78c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:20 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:20 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:18:20 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:20 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:20 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:23 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:23 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:23 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4942e36ed4eff88c7bbc4efc62dff62ea0c173f7f2fabe2810cf279cdce96877`  
		Last Modified: Sat, 19 Dec 2026 02:18:41 GMT  
		Size: 119.6 MB (119556859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f48ce9775fdd409414839233cc71562251a43d974061412b9b862d9999ab127d`  
		Last Modified: Sat, 19 Dec 2026 02:18:39 GMT  
		Size: 31.9 MB (31852966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5c374625cdef0c7354fa75c7d6ca255cfda12d6d452875ac5fc00b4d4939fe`  
		Last Modified: Sat, 19 Dec 2026 02:18:38 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:85b475fa707c404f6813bd033ee8b1bdce7d1efedaf0f11bc6e806795d02a12c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:400bf71e53c6bcfa922647f334723ac3bcd8e9c4e834a6d30d4e660e9439e830`

```dockerfile
```

-	Layers:
	-	`sha256:679e7f64bfe2cde0baf02e0561810614281e27667a9dafbb45f57d0f6675f984`  
		Last Modified: Sat, 19 Dec 2026 02:18:37 GMT  
		Size: 13.9 KB (13874 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2` - linux; arm variant v7

```console
$ docker pull nim@sha256:d24fcac2c2cdc68de33fd58adda6c433a0dd99f33a9a94862e9536076fb882d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.4 MB (145388520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3994ceb33cdc48eb90cb47adba7886803935e4e6c280d290b50f45f0f0c144c9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:23:34 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:23:34 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:24:01 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:24:01 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:24:01 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c8fc83962246a29bcfbbc535803b10f724df4fa581b8484f2b108cd27e31d`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 89.0 MB (89010286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:552886ad7e7f10c90f80162ed0a699697c7b56dad5c5f054913e3aa736d35c77`  
		Last Modified: Sat, 19 Dec 2026 02:24:09 GMT  
		Size: 32.4 MB (32412722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89e3b9c774a444d98a4076e3370000d593256e2a28e72bec180ab73b04a115cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:09 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:5ac90815bd4ed7a051e1922b895922f04d6b2cc70f30cf4943dbca6fc48c20c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f24a7627a497db6b5c3a82a0b46e1c2b4ad6c7b77d516bfe9b1e4f4bcd653`

```dockerfile
```

-	Layers:
	-	`sha256:e5ad7463a9d6c748089176e954d16d76b087be4733a642b0026c88e979f10458`  
		Last Modified: Sat, 19 Dec 2026 02:24:08 GMT  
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
$ docker pull nim@sha256:78c1d24a6104e2d3bfea486af95d6fb0f07b463c6679e5200936928d42ac26f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.4 MB (181394639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ef2ba449e337d108242c5bb49da0c846fb355795e394c7278836977a9ed170c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:16:07 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:07 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:16:07 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:07 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:07 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:16:10 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:16:10 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:16:10 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a590d62854384f26d47159793b75c82a32992efe52d57660e90ec110e41317d`  
		Last Modified: Sat, 19 Dec 2026 02:16:29 GMT  
		Size: 118.6 MB (118557157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68ce853e3da98aa37a9e928d86a694598d81c15ce9569f0703189146874db3b6`  
		Last Modified: Sat, 19 Dec 2026 02:16:28 GMT  
		Size: 33.6 MB (33594801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc6feff50638af43d0edc0fd2601186a327aacd388bbd09038716dc2011494a5`  
		Last Modified: Sat, 19 Dec 2026 02:16:26 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2` - unknown; unknown

```console
$ docker pull nim@sha256:6320e963a0bd25e1e7bf4ae24513849f4f8df2d06a14ddbf66350248d76e7ffe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.8 KB (13850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:414f808809c54077340beb45bcfb96bc13dfe2db68934b2e2e60826b7b896927`

```dockerfile
```

-	Layers:
	-	`sha256:e791cdaaee190895da0f7e7b61c6e34b48b940fbe2a0cb4707e46cb6bcf3f540`  
		Last Modified: Sat, 19 Dec 2026 02:16:26 GMT  
		Size: 13.8 KB (13850 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.2.14`

```console
$ docker pull nim@sha256:b5417f1000da5167acb88cae9f3f42803de3b9c8b2f4e16ceeee88a44ac0bf9d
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
$ docker pull nim@sha256:d0c49735d96e425276a0198264c0afd045a574938eac3682f84174bf2d5eba2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **179.7 MB (179663772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b48514baad283abcb468fa6a778dfe9c7f33102828ea9dac88c96c864fd78c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:20 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:20 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:18:20 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:20 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:20 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:23 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:23 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:23 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4942e36ed4eff88c7bbc4efc62dff62ea0c173f7f2fabe2810cf279cdce96877`  
		Last Modified: Sat, 19 Dec 2026 02:18:41 GMT  
		Size: 119.6 MB (119556859 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f48ce9775fdd409414839233cc71562251a43d974061412b9b862d9999ab127d`  
		Last Modified: Sat, 19 Dec 2026 02:18:39 GMT  
		Size: 31.9 MB (31852966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5c374625cdef0c7354fa75c7d6ca255cfda12d6d452875ac5fc00b4d4939fe`  
		Last Modified: Sat, 19 Dec 2026 02:18:38 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:85b475fa707c404f6813bd033ee8b1bdce7d1efedaf0f11bc6e806795d02a12c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:400bf71e53c6bcfa922647f334723ac3bcd8e9c4e834a6d30d4e660e9439e830`

```dockerfile
```

-	Layers:
	-	`sha256:679e7f64bfe2cde0baf02e0561810614281e27667a9dafbb45f57d0f6675f984`  
		Last Modified: Sat, 19 Dec 2026 02:18:37 GMT  
		Size: 13.9 KB (13874 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.2.14` - linux; arm variant v7

```console
$ docker pull nim@sha256:d24fcac2c2cdc68de33fd58adda6c433a0dd99f33a9a94862e9536076fb882d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **145.4 MB (145388520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3994ceb33cdc48eb90cb47adba7886803935e4e6c280d290b50f45f0f0c144c9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:23:34 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:23:34 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:24:01 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:24:01 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:24:01 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c8fc83962246a29bcfbbc535803b10f724df4fa581b8484f2b108cd27e31d`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 89.0 MB (89010286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:552886ad7e7f10c90f80162ed0a699697c7b56dad5c5f054913e3aa736d35c77`  
		Last Modified: Sat, 19 Dec 2026 02:24:09 GMT  
		Size: 32.4 MB (32412722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89e3b9c774a444d98a4076e3370000d593256e2a28e72bec180ab73b04a115cf`  
		Last Modified: Sat, 19 Dec 2026 02:24:09 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:5ac90815bd4ed7a051e1922b895922f04d6b2cc70f30cf4943dbca6fc48c20c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.9 KB (13947 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:942f24a7627a497db6b5c3a82a0b46e1c2b4ad6c7b77d516bfe9b1e4f4bcd653`

```dockerfile
```

-	Layers:
	-	`sha256:e5ad7463a9d6c748089176e954d16d76b087be4733a642b0026c88e979f10458`  
		Last Modified: Sat, 19 Dec 2026 02:24:08 GMT  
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
$ docker pull nim@sha256:78c1d24a6104e2d3bfea486af95d6fb0f07b463c6679e5200936928d42ac26f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **181.4 MB (181394639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ef2ba449e337d108242c5bb49da0c846fb355795e394c7278836977a9ed170c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:16:07 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:07 GMT
ENV NIM_VERSION=2.2.14
# Sat, 19 Dec 2026 02:16:07 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:07 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:07 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:16:10 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x64.tar.xz'; sha256='c1cbd106f9ff0c856e38abebd0ac9503c23aa3393174fcfc3307ee3b2bfe909a' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_arm64.tar.xz'; sha256='74c03927d88f935a9acf18576d599eceb3d6f6bd1f7a4d267675c4b6007b901f' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_x32.tar.xz'; sha256='0d91cd7e71db216ef880c309450f2878e5ac10478b014ab63e00f063e93dcc57' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-10-28-version-2-2-c5c2337564e347bb8252a510c79a74817a670231/nim-2.2.14-linux_armv7l.tar.xz'; sha256='3852e6b15e0182a3643987b59efe1bb4cf7206ab7a247b9670654304492bd7c2' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.2.14";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:16:10 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:16:10 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a590d62854384f26d47159793b75c82a32992efe52d57660e90ec110e41317d`  
		Last Modified: Sat, 19 Dec 2026 02:16:29 GMT  
		Size: 118.6 MB (118557157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68ce853e3da98aa37a9e928d86a694598d81c15ce9569f0703189146874db3b6`  
		Last Modified: Sat, 19 Dec 2026 02:16:28 GMT  
		Size: 33.6 MB (33594801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc6feff50638af43d0edc0fd2601186a327aacd388bbd09038716dc2011494a5`  
		Last Modified: Sat, 19 Dec 2026 02:16:26 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.2.14` - unknown; unknown

```console
$ docker pull nim@sha256:6320e963a0bd25e1e7bf4ae24513849f4f8df2d06a14ddbf66350248d76e7ffe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.8 KB (13850 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:414f808809c54077340beb45bcfb96bc13dfe2db68934b2e2e60826b7b896927`

```dockerfile
```

-	Layers:
	-	`sha256:e791cdaaee190895da0f7e7b61c6e34b48b940fbe2a0cb4707e46cb6bcf3f540`  
		Last Modified: Sat, 19 Dec 2026 02:16:26 GMT  
		Size: 13.8 KB (13850 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.4`

```console
$ docker pull nim@sha256:fc897e65ebabb903bf93f72c5e63f3fe6d11b79ba95a75ab843310507a439321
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
$ docker pull nim@sha256:520a126de538ba614492e6a6fb9908966a923ba559d56a78a20ace1241b77d7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.6 MB (194566656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b7ec37a3c1c7ecec0656551f36877f19479b96610a7dabf9b63f8519e7b39fa`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:13 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:16 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:16 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:16 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bd2336f2e42732b406c87465cc04d9b0d5d8e77b4c4c1419f3e3f749c11e8c`  
		Last Modified: Sat, 19 Dec 2026 02:18:34 GMT  
		Size: 119.6 MB (119556913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3bd627be367c1944be0901b606b9866987a4e534d3b1042bae9b0ea158fe1fa`  
		Last Modified: Sat, 19 Dec 2026 02:18:33 GMT  
		Size: 46.8 MB (46755797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9b242708c5fa9d41af39df79cc3c29a464d1fa194dae4099b4ea84831dcff2`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:f7bc97e123ce6db4b72fdca2922e9e79179a87b3a3f48c778bd933dcdd6dca7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cc6b9d1a8586adf36f93194cfc6c5fced68eccc4190ff199559d6ec9e7ed614`

```dockerfile
```

-	Layers:
	-	`sha256:17fc9c1541859f8356e3f5468cd5063c9a416b74c76c7445dcd7d30a545bb84c`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4` - linux; arm variant v7

```console
$ docker pull nim@sha256:74fa4854f43d4faa9e9eee19af136aadff7ad097cddd296c8e54c30b21aaeead
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167798463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e60751b4d25337ef9d5e1cfeb389226edf7b7dbc4d63cc82ec1854fa3e08c6eb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:23:34 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:23:34 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:23:39 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:23:39 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:23:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c8fc83962246a29bcfbbc535803b10f724df4fa581b8484f2b108cd27e31d`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 89.0 MB (89010286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e116a33bac43afc4fc43cf9b6d43fe21d2413c915bb42ef3d5ef342ff05ed5b`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 54.8 MB (54822665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ec232607dbfd19052165abb1625e27a4e65a1a21e812c6c63e3a5c82525f2e3`  
		Last Modified: Sat, 19 Dec 2026 02:23:50 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:a6a74107198ae8d5a8b59580a0cb5002607de6802a723c6b31dcbf38eea2322f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0cce85658c013bb467bdb06ec90fb95043abf6bd094091954b1473f8f216b82`

```dockerfile
```

-	Layers:
	-	`sha256:651fd0e30288940e76ae8d3ea69952af8676dc1fbe9077f011fa72faeb283838`  
		Last Modified: Sat, 19 Dec 2026 02:23:49 GMT  
		Size: 14.5 KB (14518 bytes)  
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
$ docker pull nim@sha256:8a30c1ec0f2db3784072d33f5436c7bb224857c135534faf9e741897985a899b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.7 MB (198729639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e9964efe7b7e06229b4821d9877190c7c9f69a4db2044125d92dd3d943d09ee`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:58 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:58 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:16:02 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:16:02 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:16:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d1996b796b69d14b33d31b4f82c9214afdfd38e208014027bd5d3f227f01a3`  
		Last Modified: Sat, 19 Dec 2026 02:16:21 GMT  
		Size: 118.6 MB (118557316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7c6e15ebdae82cf4c704fb37622ecec7fbf512988a5bfa9b82a81cd2c28207`  
		Last Modified: Sat, 19 Dec 2026 02:16:19 GMT  
		Size: 50.9 MB (50929641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8961474261e42b595e053fad3b3acadbd76bb342ec8899033033f854139032ae`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4` - unknown; unknown

```console
$ docker pull nim@sha256:9f4d56e7adb465242fe1c520576f61f9efed02671f91967b07f00ba3dabf62e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e30e3e8006fe65f2b9a364c35b37f18264f43b815be6066b4fd4b7f1fc5cf0e6`

```dockerfile
```

-	Layers:
	-	`sha256:e2f63ee3312fb914c70a02dff61bd762b96fcce23aa8c076480edd5f0fd81ec4`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.4.2`

```console
$ docker pull nim@sha256:5726af560383231cb2a0eca09b0f02c42ec77e9a706a7b3a68bf9ddc99f8448e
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
$ docker pull nim@sha256:c94d10b958a989f2f5140dbb34bb1d46382efcbcaf3b78658edb9631612e76bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **193.2 MB (193184054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:788a8e96c459cadc4e5112af2152ad2a30e3050cf46fe02b5b0bfdc68f38fd64`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:15 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:15 GMT
ENV NIM_VERSION=2.4.2
# Sat, 19 Dec 2026 02:18:15 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:15 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:15 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:18 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:18 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:18 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0804b0317a88f483460cf3188a282f8cb2fca90be31f8cef5798569db5e3e2d`  
		Last Modified: Sat, 19 Dec 2026 02:18:36 GMT  
		Size: 119.6 MB (119556245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cce43260b31b18876e28cdbb278598c7041ef36657b58ea2a3368561ec349d9`  
		Last Modified: Sat, 19 Dec 2026 02:18:34 GMT  
		Size: 45.4 MB (45373863 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74124803d47b2e783ccb91b01ad7f52fb948bda679f0feb18433c41b0a7cfa68`  
		Last Modified: Sat, 19 Dec 2026 02:18:33 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:47221bbb20f10e8d59c49ef1e5e9495061d73ae948aa64cb22cd8bb40a6ade19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.6 KB (13569 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2ab2b7eac3c5e91655da1fa1cd48b5d810971c1c47ae4be1b79be6cb5a1f7f8`

```dockerfile
```

-	Layers:
	-	`sha256:a28e6f342ceb0d56461ac7b265195ae84956a802b47b4f90d0e94d1f513eecc7`  
		Last Modified: Sat, 19 Dec 2026 02:18:32 GMT  
		Size: 13.6 KB (13569 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.2` - linux; arm variant v7

```console
$ docker pull nim@sha256:c03a58685c45f77dbffd8897d13e14a4e0572fcb75be7561300fbd0c57590794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **166.3 MB (166313954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:657112e6c4718d0c0bb7f6090094159d2b88b794650dcc8aad439955c33701e2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:24:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:24:14 GMT
ENV NIM_VERSION=2.4.2
# Sat, 19 Dec 2026 02:24:14 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:24:14 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:24:14 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:24:18 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:24:18 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:24:18 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86670b4aaf70320196e176968075d7149a2da0215081e2aab75e4931246fee46`  
		Last Modified: Sat, 19 Dec 2026 02:24:32 GMT  
		Size: 89.0 MB (89010124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7ec5fed545d4c980d9de6b170b06beaef1b7c8ec75e54c1e2bd41090fabfcc9`  
		Last Modified: Sat, 19 Dec 2026 02:24:31 GMT  
		Size: 53.3 MB (53338318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2befa7a2ab1c76cd809519cf271943a4e15af88810cc3203aa460c5dc78d944`  
		Last Modified: Sat, 19 Dec 2026 02:24:29 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:5bc7bfa6290b67402cfcd070df5cd4cb034dcc9a92c97f5c06b311ab7231fc43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.6 KB (13635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:728d32c2db37713bc794a7175dc58c676bcb833f17e51aa4935c16666ff29fe5`

```dockerfile
```

-	Layers:
	-	`sha256:2f457cf414047a9a1c76912e47609750715f6d2dbdc1f5446b3d6c463e178d10`  
		Last Modified: Sat, 19 Dec 2026 02:24:29 GMT  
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
$ docker pull nim@sha256:49df2a958326547da147c1822b8007be7fbbb88282823ed60c4a3f82c636dc58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **197.3 MB (197288271 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1474e17447fa437b9076c8a99d69e38de2e38a9b0fde48aafb43c49352a5554`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:16:05 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:05 GMT
ENV NIM_VERSION=2.4.2
# Sat, 19 Dec 2026 02:16:05 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:05 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:16:05 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:16:10 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x64.tar.xz'; sha256='0ee5b16e81852a956d4fddb4aa44b5958c645c992132fa43be45f489573ee325' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_arm64.tar.xz'; sha256='58e86d84e679d003ec04320b2411cd10aefd942132f9eaf6c583012b22be3595' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_x32.tar.xz'; sha256='52c50476d396444224ee1e45d139888f7e247ff314ef4da936ef31115c948a5a' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-11-13-version-2-4-b27dcb4f70883978e984e427cc24b64eeb7c875f/nim-2.4.2-linux_armv7l.tar.xz'; sha256='def8eab70da055ee526059238499ff4d20bf920157ac33c367664699eeb1e1e9' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.2";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:16:10 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:16:10 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5d5a24c1cf2dcddb2e7144c54c48a037ca4e3896adc5b74d99f4ab3ce6b84ae`  
		Last Modified: Sat, 19 Dec 2026 02:16:30 GMT  
		Size: 118.6 MB (118557102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e31f67e94828fa60e3cf1c0913c228ae8dc6495c6fd551a3a465fe39353a32e4`  
		Last Modified: Sat, 19 Dec 2026 02:16:29 GMT  
		Size: 49.5 MB (49488488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc6feff50638af43d0edc0fd2601186a327aacd388bbd09038716dc2011494a5`  
		Last Modified: Sat, 19 Dec 2026 02:16:26 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.2` - unknown; unknown

```console
$ docker pull nim@sha256:6bd88979aade6675a65669f0b198dc8a769a0e2668f112cd0e85d5f22a62d740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.6 KB (13550 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edd920d74d785f2cee778d8448bc90d1ce68cb9d6addaddbbe93d61a749805cf`

```dockerfile
```

-	Layers:
	-	`sha256:5c4ec4733dd92aafb0623727c023c36b5d634b505a013d6d21427af5015d94aa`  
		Last Modified: Sat, 19 Dec 2026 02:16:26 GMT  
		Size: 13.6 KB (13550 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:2.4.4`

```console
$ docker pull nim@sha256:fc897e65ebabb903bf93f72c5e63f3fe6d11b79ba95a75ab843310507a439321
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
$ docker pull nim@sha256:520a126de538ba614492e6a6fb9908966a923ba559d56a78a20ace1241b77d7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.6 MB (194566656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b7ec37a3c1c7ecec0656551f36877f19479b96610a7dabf9b63f8519e7b39fa`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:13 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:16 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:16 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:16 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bd2336f2e42732b406c87465cc04d9b0d5d8e77b4c4c1419f3e3f749c11e8c`  
		Last Modified: Sat, 19 Dec 2026 02:18:34 GMT  
		Size: 119.6 MB (119556913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3bd627be367c1944be0901b606b9866987a4e534d3b1042bae9b0ea158fe1fa`  
		Last Modified: Sat, 19 Dec 2026 02:18:33 GMT  
		Size: 46.8 MB (46755797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9b242708c5fa9d41af39df79cc3c29a464d1fa194dae4099b4ea84831dcff2`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:f7bc97e123ce6db4b72fdca2922e9e79179a87b3a3f48c778bd933dcdd6dca7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cc6b9d1a8586adf36f93194cfc6c5fced68eccc4190ff199559d6ec9e7ed614`

```dockerfile
```

-	Layers:
	-	`sha256:17fc9c1541859f8356e3f5468cd5063c9a416b74c76c7445dcd7d30a545bb84c`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:2.4.4` - linux; arm variant v7

```console
$ docker pull nim@sha256:74fa4854f43d4faa9e9eee19af136aadff7ad097cddd296c8e54c30b21aaeead
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167798463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e60751b4d25337ef9d5e1cfeb389226edf7b7dbc4d63cc82ec1854fa3e08c6eb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:23:34 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:23:34 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:23:39 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:23:39 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:23:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c8fc83962246a29bcfbbc535803b10f724df4fa581b8484f2b108cd27e31d`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 89.0 MB (89010286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e116a33bac43afc4fc43cf9b6d43fe21d2413c915bb42ef3d5ef342ff05ed5b`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 54.8 MB (54822665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ec232607dbfd19052165abb1625e27a4e65a1a21e812c6c63e3a5c82525f2e3`  
		Last Modified: Sat, 19 Dec 2026 02:23:50 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:a6a74107198ae8d5a8b59580a0cb5002607de6802a723c6b31dcbf38eea2322f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0cce85658c013bb467bdb06ec90fb95043abf6bd094091954b1473f8f216b82`

```dockerfile
```

-	Layers:
	-	`sha256:651fd0e30288940e76ae8d3ea69952af8676dc1fbe9077f011fa72faeb283838`  
		Last Modified: Sat, 19 Dec 2026 02:23:49 GMT  
		Size: 14.5 KB (14518 bytes)  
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
$ docker pull nim@sha256:8a30c1ec0f2db3784072d33f5436c7bb224857c135534faf9e741897985a899b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.7 MB (198729639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e9964efe7b7e06229b4821d9877190c7c9f69a4db2044125d92dd3d943d09ee`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:58 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:58 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:16:02 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:16:02 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:16:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d1996b796b69d14b33d31b4f82c9214afdfd38e208014027bd5d3f227f01a3`  
		Last Modified: Sat, 19 Dec 2026 02:16:21 GMT  
		Size: 118.6 MB (118557316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7c6e15ebdae82cf4c704fb37622ecec7fbf512988a5bfa9b82a81cd2c28207`  
		Last Modified: Sat, 19 Dec 2026 02:16:19 GMT  
		Size: 50.9 MB (50929641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8961474261e42b595e053fad3b3acadbd76bb342ec8899033033f854139032ae`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:2.4.4` - unknown; unknown

```console
$ docker pull nim@sha256:9f4d56e7adb465242fe1c520576f61f9efed02671f91967b07f00ba3dabf62e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e30e3e8006fe65f2b9a364c35b37f18264f43b815be6066b4fd4b7f1fc5cf0e6`

```dockerfile
```

-	Layers:
	-	`sha256:e2f63ee3312fb914c70a02dff61bd762b96fcce23aa8c076480edd5f0fd81ec4`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json

## `nim:latest`

```console
$ docker pull nim@sha256:fc897e65ebabb903bf93f72c5e63f3fe6d11b79ba95a75ab843310507a439321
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
$ docker pull nim@sha256:520a126de538ba614492e6a6fb9908966a923ba559d56a78a20ace1241b77d7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **194.6 MB (194566656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b7ec37a3c1c7ecec0656551f36877f19479b96610a7dabf9b63f8519e7b39fa`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:18:13 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:18:13 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:18:13 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:18:16 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:18:16 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:18:16 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bd2336f2e42732b406c87465cc04d9b0d5d8e77b4c4c1419f3e3f749c11e8c`  
		Last Modified: Sat, 19 Dec 2026 02:18:34 GMT  
		Size: 119.6 MB (119556913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3bd627be367c1944be0901b606b9866987a4e534d3b1042bae9b0ea158fe1fa`  
		Last Modified: Sat, 19 Dec 2026 02:18:33 GMT  
		Size: 46.8 MB (46755797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a9b242708c5fa9d41af39df79cc3c29a464d1fa194dae4099b4ea84831dcff2`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:f7bc97e123ce6db4b72fdca2922e9e79179a87b3a3f48c778bd933dcdd6dca7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cc6b9d1a8586adf36f93194cfc6c5fced68eccc4190ff199559d6ec9e7ed614`

```dockerfile
```

-	Layers:
	-	`sha256:17fc9c1541859f8356e3f5468cd5063c9a416b74c76c7445dcd7d30a545bb84c`  
		Last Modified: Sat, 19 Dec 2026 02:18:31 GMT  
		Size: 14.4 KB (14430 bytes)  
		MIME: application/vnd.in-toto+json

### `nim:latest` - linux; arm variant v7

```console
$ docker pull nim@sha256:74fa4854f43d4faa9e9eee19af136aadff7ad097cddd296c8e54c30b21aaeead
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **167.8 MB (167798463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e60751b4d25337ef9d5e1cfeb389226edf7b7dbc4d63cc82ec1854fa3e08c6eb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:23:34 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:23:34 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:23:34 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:23:39 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:23:39 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:23:39 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295c8fc83962246a29bcfbbc535803b10f724df4fa581b8484f2b108cd27e31d`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 89.0 MB (89010286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e116a33bac43afc4fc43cf9b6d43fe21d2413c915bb42ef3d5ef342ff05ed5b`  
		Last Modified: Sat, 19 Dec 2026 02:23:52 GMT  
		Size: 54.8 MB (54822665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ec232607dbfd19052165abb1625e27a4e65a1a21e812c6c63e3a5c82525f2e3`  
		Last Modified: Sat, 19 Dec 2026 02:23:50 GMT  
		Size: 132.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:a6a74107198ae8d5a8b59580a0cb5002607de6802a723c6b31dcbf38eea2322f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.5 KB (14518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0cce85658c013bb467bdb06ec90fb95043abf6bd094091954b1473f8f216b82`

```dockerfile
```

-	Layers:
	-	`sha256:651fd0e30288940e76ae8d3ea69952af8676dc1fbe9077f011fa72faeb283838`  
		Last Modified: Sat, 19 Dec 2026 02:23:49 GMT  
		Size: 14.5 KB (14518 bytes)  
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
$ docker pull nim@sha256:8a30c1ec0f2db3784072d33f5436c7bb224857c135534faf9e741897985a899b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **198.7 MB (198729639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e9964efe7b7e06229b4821d9877190c7c9f69a4db2044125d92dd3d943d09ee`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:15:58 GMT
RUN set -eux;   apt-get update;   apt-get install -y --no-install-recommends     gcc     g++     libc6-dev     git     ca-certificates     openssl     curl     xz-utils     libpcre3-dev libpcre3   ;   rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:15:58 GMT
ENV NIM_VERSION=2.4.4
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
ENV PATH=/root/.nimble/bin:/opt/nim/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:15:58 GMT
WORKDIR /tmp
# Sat, 19 Dec 2026 02:16:02 GMT
RUN set -eux;   dpkgArch="$(dpkg --print-architecture)";   case "${dpkgArch}" in     amd64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x64.tar.xz'; sha256='8b6b8f7c633d2dd90051dbf22ab3b7cbac24a59d33dcf9a6426dceac2ac4ecd2' ;;     arm64) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_arm64.tar.xz'; sha256='b951de829180147c75f53cc253b0e10129a538d986de26d11096412612df879b' ;;     i386) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_x32.tar.xz'; sha256='5384c0a11385a1f105e4c3f441cad9574bc49a50299434792004103654610b02' ;;     armhf) url='https://github.com/nim-lang/nightlies/releases/download/2026-12-14-version-2-4-fb70e19b9ad56e973408e95ddbf90eced9c41ce9/nim-2.4.4-linux_armv7l.tar.xz'; sha256='4cb83bdb4d603cf6d31f1976934bc3254d20ff3dec717b7cbe8d211549c70173' ;;     *) echo >&2 "error: unsupported architecture: ${dpkgArch}"; exit 1 ;;   esac;   curl --fail --location "$url" --output nim.tar.xz;   echo "$sha256 *nim.tar.xz" | sha256sum --check --strict -;   mkdir -p /opt/nim;   tar -xJf nim.tar.xz --strip-components=1 --directory /opt/nim "nim-2.4.4";   rm nim.tar.xz;   nim --version # buildkit
# Sat, 19 Dec 2026 02:16:02 GMT
WORKDIR /usr/src/app
# Sat, 19 Dec 2026 02:16:02 GMT
CMD ["bash"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d1996b796b69d14b33d31b4f82c9214afdfd38e208014027bd5d3f227f01a3`  
		Last Modified: Sat, 19 Dec 2026 02:16:21 GMT  
		Size: 118.6 MB (118557316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7c6e15ebdae82cf4c704fb37622ecec7fbf512988a5bfa9b82a81cd2c28207`  
		Last Modified: Sat, 19 Dec 2026 02:16:19 GMT  
		Size: 50.9 MB (50929641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8961474261e42b595e053fad3b3acadbd76bb342ec8899033033f854139032ae`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 133.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nim:latest` - unknown; unknown

```console
$ docker pull nim@sha256:9f4d56e7adb465242fe1c520576f61f9efed02671f91967b07f00ba3dabf62e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.4 KB (14396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e30e3e8006fe65f2b9a364c35b37f18264f43b815be6066b4fd4b7f1fc5cf0e6`

```dockerfile
```

-	Layers:
	-	`sha256:e2f63ee3312fb914c70a02dff61bd762b96fcce23aa8c076480edd5f0fd81ec4`  
		Last Modified: Sat, 19 Dec 2026 02:16:17 GMT  
		Size: 14.4 KB (14396 bytes)  
		MIME: application/vnd.in-toto+json
