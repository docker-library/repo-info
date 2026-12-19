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
