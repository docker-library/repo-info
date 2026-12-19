## `golang:1-bookworm`

```console
$ docker pull golang@sha256:c86144cee9ad7147914f483dad1b52a6442f6330eb5f092b9647d1719822990c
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

### `golang:1-bookworm` - linux; amd64

```console
$ docker pull golang@sha256:d0734662b38262ef9459e5e277c06ecc8764b0e0fe423832aad928f1be565a65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **300.9 MB (300921950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a8feea804651ce50932b36253b27566fe2bdca8289455a324aae2da2375dbce`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:25 GMT
ENV GOLANG_VERSION=1.27.5
# Sat, 19 Dec 2026 04:15:25 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 04:15:25 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 04:15:25 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:15:25 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 04:15:28 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 04:15:28 GMT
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
	-	`sha256:211ab87b935343569672ef71b7a3b847808af1054745b4fccefc6addc440058d`  
		Last Modified: Sat, 19 Dec 2026 04:15:56 GMT  
		Size: 92.8 MB (92774472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690722e8f1df5048295007d73ea58a54f9aa14d3b57620d0c399b4aea0e5ad19`  
		Last Modified: Tue, 08 Dec 2026 18:11:54 GMT  
		Size: 71.3 MB (71307713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dfc3a0a0d85fb573a79e4b92a31902f617a46cca9acd37ca163bdaf4e7738fa`  
		Last Modified: Sat, 19 Dec 2026 04:15:50 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:f0eb09e97d50290c8e2c24db0a29530a7a71c1b0d5849ac3d439ae9aefedca39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10613167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac0ca90a9fc0983dac4bca1d3cdf0f353ed3cccde627d43de04db4847ad09e41`

```dockerfile
```

-	Layers:
	-	`sha256:e2da4827920799eac5dcb19391997277a01528e3a5e63649802623cb67af170d`  
		Last Modified: Sat, 19 Dec 2026 04:15:54 GMT  
		Size: 10.6 MB (10585948 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e0f7e80abc1077f806b405773a7376d13cb11126bc81914d8a80f338681f75f`  
		Last Modified: Sat, 19 Dec 2026 04:15:53 GMT  
		Size: 27.2 KB (27219 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; arm variant v7

```console
$ docker pull golang@sha256:ba07c808d72e1f9e05e9dc7c8fca6e311f56e1955670175271e5e67ac88a3d38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **262.2 MB (262167945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86baf5a8b6a1bbfd461ece0f62924abd21c9dc3d0b49ecf173e4d6a7e7acd17c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:18:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:46:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:12:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:12:51 GMT
ENV GOLANG_VERSION=1.27.5
# Sat, 19 Dec 2026 05:12:51 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 05:12:51 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 05:12:51 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:12:51 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 05:12:53 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 05:12:53 GMT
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
	-	`sha256:df3efc57146c2d407196ceb5419f10a3e3d173d54cc4cc69b702c609bfee2004`  
		Last Modified: Sat, 19 Dec 2026 05:13:18 GMT  
		Size: 66.6 MB (66639631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab1b16b7ce700d88e00cf2de6e1615fb85096a45e14844432f05fdb0d32a09a`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 69.8 MB (69819640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:774647f6f537f868b789434c37214468195c5f47cdff3ea95f9e3920117ada55`  
		Last Modified: Sat, 19 Dec 2026 05:13:16 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:c2d9ee8efe8b5a3fc7d68b5d5e19b2d35759f279df1fb976ccf23ccb4fd6317d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.4 MB (10412114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6139c4f158d856a522c3a46bc95ce6b587c540b2689447b77ec22a92afddb4ae`

```dockerfile
```

-	Layers:
	-	`sha256:ba32672976d7cd1c4c93deab25a61baaf2b487fbc7feb443b3b93ebfe1d5ffbf`  
		Last Modified: Sat, 19 Dec 2026 05:13:17 GMT  
		Size: 10.4 MB (10384789 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b9788fec3a93409403577b0c5d94a37559966aaa6783a1b70f75ad7af29928dc`  
		Last Modified: Sat, 19 Dec 2026 05:13:16 GMT  
		Size: 27.3 KB (27325 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:ae5b1b9a61c994354fa569b38ad9197e028ef7b56aeaae78135200eceb18bd82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **291.1 MB (291126060 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d28cb4d0da671bc69a3d7f912c65b4e72a882339196fccda1bbe9ef58ea24343`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:17:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:17:12 GMT
ENV GOLANG_VERSION=1.27.5
# Sat, 19 Dec 2026 04:17:12 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 04:17:12 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 04:17:12 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:17:12 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 04:17:14 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 04:17:14 GMT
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
	-	`sha256:25656087ec0869d40cd8037806e752687116783332212c326af739a0b78e4b1b`  
		Last Modified: Sat, 19 Dec 2026 04:17:40 GMT  
		Size: 86.9 MB (86856516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30df7d44bdca00bae76585b51d2ab12fc444a5c66cb82790ee57428d43e6355c`  
		Last Modified: Sat, 19 Dec 2026 04:17:37 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:499c41938fde249974aff2a8e212fcdc8d8a5ac9bf492fc068ed2078a8ca6e83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10641150 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e39673a59fb5adb693b6be1ea9d5617fbd4e929d5411ba5610a4501ab186a21b`

```dockerfile
```

-	Layers:
	-	`sha256:8e4015f86162871e552ec88a783ed8e7181c197a6e3da7a2c85e9fed56bc4415`  
		Last Modified: Sat, 19 Dec 2026 04:17:38 GMT  
		Size: 10.6 MB (10613797 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:801c0e5a83dba9f2f003d695fc91925d20fe3922a4f46aa2fc1db8ea038d1fad`  
		Last Modified: Sat, 19 Dec 2026 04:17:37 GMT  
		Size: 27.4 KB (27353 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; 386

```console
$ docker pull golang@sha256:ca7a4ecc42856235700ae964e92fbc887c7cba6d1247d1c4a78968e4c1f65552
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **300.2 MB (300196877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f012349f5491cb6fce651495069dae20ad0f2de412d4f73b8a4699baae638ee0`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:21:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:23 GMT
ENV GOLANG_VERSION=1.27.5
# Sat, 19 Dec 2026 04:15:23 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 04:15:23 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 04:15:23 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:15:23 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 04:15:28 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 04:15:28 GMT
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
	-	`sha256:d1335ec4b9fe452933509d5888cbc8ed116561d31da7a4e8e4749cd67f626e74`  
		Last Modified: Sat, 19 Dec 2026 04:15:52 GMT  
		Size: 90.2 MB (90201505 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06608488adf0d2ad22b17ec59193ec09c2f72243b85395b530164b75dfd050a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:17 GMT  
		Size: 69.5 MB (69496684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dfc3a0a0d85fb573a79e4b92a31902f617a46cca9acd37ca163bdaf4e7738fa`  
		Last Modified: Sat, 19 Dec 2026 04:15:50 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:771f87765b69b29e5bc35ce3ab745d49ecdaaad01a53fe667c196aab664649e7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10589325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:902cf429f77ce200e2a313c80576daec35c37d5dbf2ba803ff19be1050934881`

```dockerfile
```

-	Layers:
	-	`sha256:56d36feac38e8f256e45da9f530d73bc65071333401ad8965e05c3dc17878f14`  
		Last Modified: Sat, 19 Dec 2026 04:15:50 GMT  
		Size: 10.6 MB (10562142 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3f28fd8d3053f3908e8f31475c3755769d73533ea93afde6da7d0bc8a5b1ca8b`  
		Last Modified: Sat, 19 Dec 2026 04:15:50 GMT  
		Size: 27.2 KB (27183 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-bookworm` - linux; ppc64le

```console
$ docker pull golang@sha256:5d336ae591905d6d966319f1136d723effc92525158c5b19f4397aa9184071c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **314.5 MB (314466128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:066074e2f6ea0dfa11ff58d66d7a936796fed78e903eefc5087bb38aad1897ef`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 06:50:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 14:03:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:29:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:28:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:28:47 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:29:10 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:29:11 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b7ed8c49f58d7cef751e5a8d933be1e5cbede20189d3feec192fcca8c63783a`  
		Last Modified: Tue, 24 Nov 2026 06:51:01 GMT  
		Size: 25.5 MB (25515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8a075a611c950b5418ef5c183f5c32939050bc2f1b43d9f568986900fa9b4b`  
		Last Modified: Tue, 24 Nov 2026 14:03:43 GMT  
		Size: 69.9 MB (69899368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:913a7ae642c2af185428f3382c18f505293dbd298a8002a5053dd4fc2235e248`  
		Last Modified: Tue, 08 Dec 2026 18:30:13 GMT  
		Size: 98.0 MB (98037881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bba621edd335231d242a0d9bdc31183d4b2161e7825c9f050dabff40abc23f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 68.6 MB (68645037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e59a4bd5c78083ab5366d2ec448bda6146422761cc7bd4ca629252b97cde7986`  
		Last Modified: Tue, 08 Dec 2026 18:30:08 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:376a8b388f8050806a95ca8c34d7e0aa91a02857978944cd6d2a55e59b361bf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10493325 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90b711780acd1ff605c6b6b17ba8d6299aa5ac95d3561bb905bcac6107ebd2b7`

```dockerfile
```

-	Layers:
	-	`sha256:c3a4f5b4c895665c3f3f75e45c227221658eb1da30c309fdb8cedf6dd85c0574`  
		Last Modified: Tue, 08 Dec 2026 18:30:09 GMT  
		Size: 10.5 MB (10466231 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:418ddae827d5a254eb769ba439a3b403d6906317538d33c8958b70d2bc2641c5`  
		Last Modified: Tue, 08 Dec 2026 18:30:09 GMT  
		Size: 27.1 KB (27094 bytes)  
		MIME: application/vnd.in-toto+json
