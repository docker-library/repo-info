## `golang:tip-20261225-bookworm`

```console
$ docker pull golang@sha256:574935f73c2e184b01ad4f91e6690d070c6c2987909d5c25498cee1462bfb3f0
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

### `golang:tip-20261225-bookworm` - linux; amd64

```console
$ docker pull golang@sha256:ad3d497ab3b73b5706d88f971cc0f4e5f8d9c2858aa76ad997c64832033af7a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.5 MB (340472623 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7111f2c1082b902a0929a6997953505e3a009d335f0925834c018444168e2ac`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:24:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:57 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:57 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:57 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:57 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:00 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:00 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3da339ba77d295af9ea9b431ecd920db107393c724166952469a3c633dc7c692`  
		Last Modified: Mon, 28 Dec 2026 19:26:26 GMT  
		Size: 92.8 MB (92774603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40e1c853e8df6641e7d8be4bd6ce5758df8650e752eb2c191105095dc8e35ec`  
		Last Modified: Mon, 28 Dec 2026 19:25:46 GMT  
		Size: 110.9 MB (110858253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0dd7120033a123c646519f789ccf70ff7922d743ffa937c850dafdd086712c9`  
		Last Modified: Mon, 28 Dec 2026 19:26:24 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:e1913fa7b8df2a55a34f4aabbc63dd10d920771f5a74a726a9b939c779b075c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10624836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b93cab415d2fd73604484cbb92a63d760e961fb7a11df9205865bab153772cf6`

```dockerfile
```

-	Layers:
	-	`sha256:278e755e3b925ad65935ca9824d316541fef3ce756771e73114da2c44f72ea0c`  
		Last Modified: Mon, 28 Dec 2026 19:26:25 GMT  
		Size: 10.6 MB (10596741 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:269b8a447587ed169cb71eaec781a3151d29c79e244e239f560621f910240977`  
		Last Modified: Mon, 28 Dec 2026 19:26:24 GMT  
		Size: 28.1 KB (28095 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-bookworm` - linux; arm variant v7

```console
$ docker pull golang@sha256:ca4bcaeb8129b82b4fdb2bb96a2bce5cd72961b40400aedc5c1adc478c3d0150
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **298.9 MB (298857205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd163de529b015616fbf5458739aba4bee810df66866ffb03934d2ac6f300693`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:23:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:32 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:32 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:32 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:32 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:36 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:36 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:766fc48bba9e646f0893b8fb21c8c4ca716cc5619338ad7c38029678c716ec16`  
		Last Modified: Sat, 19 Dec 2026 01:15:02 GMT  
		Size: 44.2 MB (44241637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48861370a35c70ab0c13ad494c9cb012361f8f4666472169fcb043e6e50e8706`  
		Last Modified: Sat, 19 Dec 2026 03:19:01 GMT  
		Size: 21.8 MB (21769665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4469759ae5a335c426bad8001b34907385a99d6ebb8d12fabd4118eff77fcaad`  
		Last Modified: Sat, 19 Dec 2026 04:46:41 GMT  
		Size: 59.7 MB (59697216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c078d4b00b30e93917cd9ad202a8edc2f16c43caca30b6672d10f94df5b4e4e2`  
		Last Modified: Mon, 28 Dec 2026 19:26:03 GMT  
		Size: 66.6 MB (66639787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d02aa3771c19d57d488497b6a9c2447ec36c29551406bea71711662949955a05`  
		Last Modified: Mon, 28 Dec 2026 19:26:04 GMT  
		Size: 106.5 MB (106508742 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:315a23fb8e5e5cd823b3e27e1f0c2549fe36432924eb37660c2ab1e3c24337dc`  
		Last Modified: Mon, 28 Dec 2026 19:26:00 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:fb1c1e7514fadb114abbe413ca095816afc60eeb3546bd845ce1c30a29dd193a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 MB (10423753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97a82f1b21c2e24bea80c1cbce6c8c585f4e8d719a47026a04dc6591c424d714`

```dockerfile
```

-	Layers:
	-	`sha256:254c3afc1d05cee6292916d96793a9f0ce130eb5491320f04ad7e40ff845fb1d`  
		Last Modified: Mon, 28 Dec 2026 19:26:01 GMT  
		Size: 10.4 MB (10395546 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b874ff3dc9bbee5324fbe44d90ed97b89958251f2435049529522d0b766a97e1`  
		Last Modified: Mon, 28 Dec 2026 19:26:00 GMT  
		Size: 28.2 KB (28207 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-bookworm` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:f5987df7490a975081b868ced1ec99c8d21506da82c3c5cbde45f09c6d9c1c11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **328.2 MB (328217598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41ba0571a5d42603a30a2973e78a1e2a93c348fe4fa6945b8edfa3828260247c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:24:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:51 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:51 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:51 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:51 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:54 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:54 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f87496e706eb90299b38daebb62a6ef415f18e9f7811e8d26da1ec3012b95558`  
		Last Modified: Mon, 28 Dec 2026 19:26:22 GMT  
		Size: 86.9 MB (86856549 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58891d5f34ac3e116979a0de7bfa6ed7ed1a507e26e172c92e258f5856e6de02`  
		Last Modified: Mon, 28 Dec 2026 19:25:37 GMT  
		Size: 105.0 MB (104960956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7be53d4cdcf97929c38c9405edc78917ff8f7d9eb68100e5167c9c481bdbe140`  
		Last Modified: Mon, 28 Dec 2026 19:26:19 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:257f9bb48975684d81bdb8f47d310472984d36382e60c355bc9a83b8dc0c5e91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.7 MB (10652797 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c433e381ecc7f3e6a0e0ffffd56540f3c4f9e17708b1c0a400ca7278e3c223`

```dockerfile
```

-	Layers:
	-	`sha256:368c1c68d9283ae01536992e9d193771fa0d1fdff120ccaecf439f1e4625f5ac`  
		Last Modified: Mon, 28 Dec 2026 19:26:20 GMT  
		Size: 10.6 MB (10624566 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7a15f05c5b4c7c04b9a6a863bd405db707734f97256154f4741ed20e26c8b04`  
		Last Modified: Mon, 28 Dec 2026 19:26:19 GMT  
		Size: 28.2 KB (28231 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-bookworm` - linux; 386

```console
$ docker pull golang@sha256:cac28639ea43313c7201a50843f5c5a3d951a8c25ab8f3425b97c6606676313f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.3 MB (339277077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a249f635bf29ad3b23d527e3c66417b6be27d3b37b11c06f2a328ac4b53778c2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:24:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:26:09 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:26:09 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:26:09 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:26:09 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:26:12 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:26:12 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc494102fedce1851c368ea4eeef26bca13b4ad68722485d58ce3b1cbfedf63`  
		Last Modified: Sat, 19 Dec 2026 02:43:21 GMT  
		Size: 24.7 MB (24703984 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e8e9e36d255b2ef4cd5527092e156cd8c1ef374563fd7d38004c59dbb1238cf`  
		Last Modified: Sat, 19 Dec 2026 03:22:10 GMT  
		Size: 66.3 MB (66278811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:231329ec7e6b4db9e87a41ceb5837db156d07111deadf25f9255574d39c1227d`  
		Last Modified: Mon, 28 Dec 2026 19:26:38 GMT  
		Size: 90.2 MB (90201743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83ce844e1c6059426355905554cec4ccc8226b130c0c177a20cc36cd19b28fec`  
		Last Modified: Mon, 28 Dec 2026 19:26:26 GMT  
		Size: 108.6 MB (108576644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62ad2793244ec842e000bae12c698860ea87975db58d66bf2a29d72e317ab6e9`  
		Last Modified: Mon, 28 Dec 2026 19:26:35 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:4c87b40c3be06c5e4b4cfa101ef702a7a1ed0a944c7473cf2b9944e253fdafd5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10600986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d202326776adfb9973cb3e0770f9c5f5293db350b87435e048f627c9a5ebdca6`

```dockerfile
```

-	Layers:
	-	`sha256:37076c47ebf724b73c05f95cea155f8ef0e4685d0df68fb86e9bcc1185b9c832`  
		Last Modified: Mon, 28 Dec 2026 19:26:36 GMT  
		Size: 10.6 MB (10572925 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ac5ee384301913512e0129b61c4d4f0484b04dc6df5d5d1ef775c7142e9d4cbe`  
		Last Modified: Mon, 28 Dec 2026 19:26:35 GMT  
		Size: 28.1 KB (28061 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261225-bookworm` - linux; ppc64le

```console
$ docker pull golang@sha256:62b8997f86dfea18dc3f4cd9430a58f48ebed53d919f42b019c3f66af5ac4a33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.6 MB (345577521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67d60815149618be0d5a626300d84dc7821f38e98ea87a17fbdd45f4030411cd`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:46:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 11:48:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 14:54:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOTOOLCHAIN=local
# Mon, 28 Dec 2026 19:25:31 GMT
ENV GOPATH=/go
# Mon, 28 Dec 2026 19:25:31 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 19:25:31 GMT
COPY /target/ / # buildkit
# Mon, 28 Dec 2026 19:25:38 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 28 Dec 2026 19:25:39 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:3ca6c6372adfd8daad98d5b6cc189a99f9807303b30f3e05015b6e191c16b9ad`  
		Last Modified: Sat, 19 Dec 2026 01:15:23 GMT  
		Size: 52.4 MB (52366796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2810d6e59720e7322a93fdc426ed7c88aeb531c55caa57fbd5b42cc982872246`  
		Last Modified: Sat, 19 Dec 2026 04:47:17 GMT  
		Size: 25.5 MB (25515085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be248a8c16616a725bd3acf7c722e13f9a426c08d6de018ff91820b5ee2bbde9`  
		Last Modified: Sat, 19 Dec 2026 11:48:58 GMT  
		Size: 69.9 MB (69899420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c2a5a702f680529dcc0963e9b3568406c896edc0596dd5bcb6a3c41bb3a4fb`  
		Last Modified: Sat, 19 Dec 2026 14:55:46 GMT  
		Size: 90.8 MB (90769865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:421b68e938e55e60bc87e664a8eae36bce85447faff0d84e3f401a56a99cefcd`  
		Last Modified: Mon, 28 Dec 2026 19:26:39 GMT  
		Size: 107.0 MB (107026197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1838387b9f58dc7f27f9c109f77b54c7fd15d74c459f2b870c1a39cbafb0e18b`  
		Last Modified: Mon, 28 Dec 2026 19:26:36 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261225-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:f996168e99b851eacf22397e2b3d31f855b5b06581bd7944b3c8a52bc6b10acf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10596099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e252bb2e9946aa202f9d4663793d27157e0374e903fc802eadf32edb5727372`

```dockerfile
```

-	Layers:
	-	`sha256:87406646857594129870f4f2aaf7045ba8f120a6fc290265741c5cd1ad691eab`  
		Last Modified: Mon, 28 Dec 2026 19:26:36 GMT  
		Size: 10.6 MB (10568133 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:251f2279b3a825001a2ca7c9607af92f2718f7c67b4d703ffeb1d1b56106b6be`  
		Last Modified: Mon, 28 Dec 2026 19:26:35 GMT  
		Size: 28.0 KB (27966 bytes)  
		MIME: application/vnd.in-toto+json
